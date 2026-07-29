# GitHub review data model

How GitHub models review feedback, and the few calls where guessing goes wrong. This is not a `gh` tutorial — it covers what is not discoverable from `gh --help` and not inferable from the REST API.

## Contents

- [Resolution state exists only in GraphQL](#resolution-state-exists-only-in-graphql)
- [Threads, review bodies, and comments are three different things](#threads-review-bodies-and-comments-are-three-different-things)
- [Replying and resolving](#replying-and-resolving)
- [Answering a review body](#answering-a-review-body)
- [Reactions carry decisions](#reactions-carry-decisions)
- [Locating a thread in the code](#locating-a-thread-in-the-code)
- [Fork pull requests](#fork-pull-requests)
- [Failure modes](#failure-modes)

## Resolution state exists only in GraphQL

REST serves review comments from `/pulls/{n}/comments`, but has no concept of a resolved conversation. `isResolved`, `isOutdated`, `viewerCanReply`, and `viewerCanResolve` exist only on the GraphQL `reviewThreads` connection, and resolving is only possible there. A run built on REST cannot tell a live thread from one closed out weeks ago, so it re-triages settled feedback — the exact failure step 2 exists to prevent.

The bundled query fetches everything the workflow needs in one call:

```bash
gh api graphql \
  -F query=@<skill-dir>/scripts/pr-feedback.graphql \
  -F owner=dotnet -F repo=runtime -F pr=131501
```

Use `-F`, not `-f`. It infers types, so `pr` arrives as the `Int!` the query declares; `-f pr=131501` sends a string and the query is rejected. `-F` is also the only one that expands `@file`.

`reviewThreads` is capped at 50 per page. When `pageInfo.hasNextPage` is true, repeat with `-F cursor=<endCursor>` and concatenate the `nodes`. The other connections use `last:` rather than `first:`, so truncation drops the *oldest* entries and keeps the newest reply in each thread — which is what the already-handled filter reads. The cost is that on a thread with more than 50 comments, `comments.nodes[0]` is no longer the comment that opened it.

## Threads, review bodies, and comments are three different things

- **Inline review thread** — anchored to a line of the diff. The only feedback GitHub can resolve.
- **Review body** — the summary text attached to a review submission. Not a thread: nothing to reply into, no resolution state.
- **Pull request comment** — a plain comment on the conversation tab. Also not resolvable.

That asymmetry drives step 6. A single decision merged across a thread and a review body publishes two different ways, and only one of them can be closed out.

## Replying and resolving

```bash
gh api graphql -f query='
  mutation($thread: ID!, $body: String!) {
    addPullRequestReviewThreadReply(
      input: { pullRequestReviewThreadId: $thread, body: $body }
    ) { comment { url } }
  }' -f thread=PRRT_kwDO... -F body=@<scratch>/reply.md

gh api graphql -f query='
  mutation($thread: ID!) {
    resolveReviewThread(input: { threadId: $thread }) { thread { id isResolved } }
  }' -f thread=PRRT_kwDO...
```

Both take the thread's `id` (`PRRT_…`), not a comment's `databaseId`. That substitution is the most common way these calls fail, and it fails with an unhelpful error.

Pass reply bodies as `-F body=@<file>` written to a scratch directory outside the working tree. Routing through a file sidesteps shell quoting and newline handling entirely, and keeping it out of the repository matters because a `reply.txt` in the worktree is one `git add -A` from being committed to the pull request. Do not hardcode a temp path: `$TMPDIR` is unset in some POSIX shells, means nothing in PowerShell, and `/tmp` is unwritable in some sandboxes. Delete the files when the run finishes.

Confirm `isResolved: true` in the response. A mutation that errors leaves the thread open, and reporting it as resolved sends the user back to a pull request that still shows unresolved conversations.

## Answering a review body

Post a pull request comment opening with a markdown link to the review:

```markdown
Re [@lateralusX's review](https://github.com/dotnet/runtime/pull/131501#pullrequestreview-1234567890):
```

Because review bodies carry no resolution state, that link is the only durable record that the body was answered. Without it there is no way to tell which review a comment responds to, and the same body gets triaged again next round.

## Reactions carry decisions

A thumbs-up from the pull request author on a reviewer's comment is a real signal — authors routinely agree that way instead of typing a reply. Each comment carries them under `reactions`:

```graphql
reactions(first: 10) { totalCount nodes { content user { login } } }
```

`content` is an enum: `THUMBS_UP`, `THUMBS_DOWN`, `LAUGH`, `HOORAY`, `CONFUSED`, `HEART`, `ROCKET`, `EYES`. Compare `user.login` against the pull request author before reading anything into it; two reviewers agreeing with each other says nothing about what the author intends to do.

Use `reactions`, not `reactionGroups`. The latter returns all eight types on every comment whether or not anyone used them, which is roughly a kilobyte of zeroes per comment and swamps the response on a busy pull request.

## Locating a thread in the code

- `line` / `startLine` — position in the **current** head commit.
- `originalLine` / `originalStartLine` — position when the comment was first made.
- `isOutdated: true` usually means `line` is `null`, because the surrounding code moved.
- `diffHunk` on the first comment — the code the reviewer actually saw.

Compare `diffHunk` against the file as it stands now rather than trusting the reported line number. Without a checkout, read the file at the head commit and pin `ref` to `headRefOid` rather than the branch name, so what you read matches the thread positions even if the branch moves mid-run:

```bash
gh api "repos/OWNER/REPO/contents/<path>?ref=<headRefOid>" \
  -H "Accept: application/vnd.github.raw"
```

The `raw` accept header returns file content directly; the default JSON response base64-encodes it into a `content` field, and decoding that differs between shells.

## Fork pull requests

Threads live on the **base** repository — the one the pull request URL points at. The local `origin` remote points at the fork and returns `NOT_FOUND`, so derive owner and repo from the URL rather than from the remote.

A local `HEAD` ahead of `headRefOid` is normal mid-round and not a reason to refuse; a different branch entirely means every line number and every "is this still true" check runs against the wrong code.

## Failure modes

**`Could not resolve to a PullRequest`** — owner and repo were taken from the fork instead of the base repository.

**`viewerCanResolve: false`** — resolving requires write access. Contributors working from a fork can reply but not resolve; reply, then tell the user a maintainer has to close the thread out.

**`viewerCanReply: false`** — the pull request is locked, or the token cannot write to the repository. Nothing to do but report it.

**`Resource not accessible by integration`** — the token lacks `repo` scope. Stop and report. Do not fall back to posting one summary comment, which scatters context away from the threads it belongs to.

**Empty `reviewThreads`, non-empty `reviews`** — the reviewers left only summary bodies. A legitimate state, not an error.

**`state` is `MERGED` or `CLOSED`** — the pull request finished while the walkthrough was in progress. Replies still post and threads still resolve, but pushing to the branch no longer affects it. Stop and tell the user; the accepted changes probably belong in a new pull request.
# GitHub CLI recipes

Exact commands for every GitHub interaction this skill performs. All of them work
identically under `bash` and `PowerShell`, which matters because the skill runs in
both the cloud agent and local terminals.

## Contents

- [Prerequisites](#prerequisites)
- [Resolving the pull request](#resolving-the-pull-request)
- [Fetching feedback](#fetching-feedback)
- [Useful jq projections](#useful-jq-projections)
- [Replying to an inline thread](#replying-to-an-inline-thread)
- [Resolving an inline thread](#resolving-an-inline-thread)
- [Replying to a top-level review or PR comment](#replying-to-a-top-level-review-or-pr-comment)
- [Reading the code under review](#reading-the-code-under-review)
- [Failure modes](#failure-modes)

## Prerequisites

```bash
gh auth status
```

The token needs `repo` scope. Replying and resolving both write to the pull request,
so an unauthenticated or read-only token fails at step 6 rather than step 1 — check
early so the user is not walked through a full triage that cannot be published.

## Resolving the pull request

`gh pr view` accepts a URL, a number, or nothing at all. With no argument it resolves
the pull request associated with the current branch, which is the common case when the
user says "address the feedback" with no further detail.

```bash
gh pr view --json number,url,title,state,headRefName,isCrossRepository,author
gh pr view 131501 --repo dotnet/runtime --json number,url
gh pr view https://github.com/dotnet/runtime/pull/131501 --json number,url
```

Derive `owner` and `repo` from the returned `url`, not from the local remote. For a
fork PR (`isCrossRepository: true`) the threads live on the **base** repository, which
is what the URL points at; the local `origin` remote points at the fork and will
return `NOT_FOUND`.

If `gh pr view` finds nothing, the branch has no pull request. Say so rather than
guessing at a number.

Confirm the local checkout matches the pull request before reading code against it:

```bash
gh pr view <ref> --json number,state,headRefName,headRefOid,isCrossRepository
git rev-parse --abbrev-ref HEAD
git rev-parse HEAD
git status --porcelain
```

A `HEAD` that differs from `headRefOid` is not automatically wrong — local commits ahead
of the remote are normal mid-round — but a different branch entirely means every line
number and every "is this still true" check is being run against the wrong code.
`gh pr checkout <ref>` switches to it, including for fork pull requests.

## Fetching feedback

One query returns everything the skill needs. `<skill-dir>` is the directory
containing `SKILL.md`.

```bash
gh api graphql \
  -F query=@<skill-dir>/scripts/pr-feedback.graphql \
  -F owner=dotnet -F repo=runtime -F pr=131501
```

`-F` infers types, so `pr` arrives as the `Int!` the query declares while `owner` and
`repo` arrive as strings. Using `-f pr=131501` sends a string and the query is rejected.

`reviewThreads` is capped at 50 per page. When
`reviewThreads.pageInfo.hasNextPage` is `true`, repeat the call with
`-F cursor=<endCursor>` and concatenate the `nodes` arrays. Most pull requests fit in
one page; skipping pagination on the ones that do not silently drops feedback.

The other connections use `last:` rather than `first:` so that truncation, when it
happens, drops the *oldest* entries. That keeps the newest review, the newest pull
request comment, and the newest reply in each thread — which is what the already-handled
filter reads. The cost is that on a thread with more than 50 comments,
`comments.nodes[0]` is no longer the comment that opened it.

## Useful jq projections

A one-line index of every unresolved thread and who spoke last:

```bash
gh api graphql -F query=@<skill-dir>/scripts/pr-feedback.graphql \
  -F owner=OWNER -F repo=REPO -F pr=N \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[]
        | select(.isResolved == false)
        | {id, path, line, outdated: .isOutdated,
           canResolve: .viewerCanResolve,
           opener: .comments.nodes[0].author.login,
           lastSpeaker: (.comments.nodes | last | .author.login),
           replies: (.comments.nodes | length)}'
```

Reviews carrying a non-empty body, with the count of inline comments submitted
alongside them — a high `inline` count next to a long body usually means the body is a
summary of those inline comments:

```bash
  --jq '.data.repository.pullRequest.reviews.nodes[]
        | select(.body != "")
        | {url, author: .author.login, state, submittedAt,
           inline: .comments.totalCount, body}'
```

Bot accounts report `__typename: "Bot"`. Note that a few review bots authenticate as
regular users, so treat a `[bot]` login suffix as an equivalent signal.

## Replying to an inline thread

```bash
gh api graphql -f query='
  mutation($thread: ID!, $body: String!) {
    addPullRequestReviewThreadReply(
      input: { pullRequestReviewThreadId: $thread, body: $body }
    ) { comment { url } }
  }' -f thread=PRRT_kwDO... -F body=@<scratch>/reply-PRRT_kwDO....md
```

Write the reply text to a uniquely named temporary file **outside the working tree** and
pass it with `-F body=@<path>`. Only `-F` expands `@file`, and routing the text through
a file avoids every quoting and newline problem that inline shell arguments introduce
across the two shells. Keeping it out of the repository matters too: a `reply.txt`
sitting in the worktree is one `git add -A` away from being committed to the pull
request. Delete the files when the run finishes.

Pick the scratch directory from the environment rather than assuming one. `$TMPDIR` is
not set in every POSIX shell and means nothing in PowerShell (`$env:TEMP` is the
equivalent), and some sandboxes disallow writing to `/tmp` at all. Any writable
directory outside the repository works; if none is obvious, ask.

The thread ID is the `id` field on the thread node (`PRRT_…`), not the comment's
`databaseId`.

## Resolving an inline thread

```bash
gh api graphql -f query='
  mutation($thread: ID!) {
    resolveReviewThread(input: { threadId: $thread }) {
      thread { id isResolved }
    }
  }' -f thread=PRRT_kwDO...
```

Confirm `isResolved: true` in the response. A mutation that returns an error leaves
the thread open, and reporting it as resolved sends the user back to a pull request
that still shows unresolved conversations.

## Replying to a top-level review or PR comment

Review bodies are not threads, so there is nothing to reply into and nothing to
resolve. Post a pull request comment instead:

```bash
gh pr comment 131501 --repo dotnet/runtime --body-file <scratch>/review-reply.md
```

Open the body with a markdown link to the review being answered:

```markdown
Re [@lateralusX's review](https://github.com/dotnet/runtime/pull/131501#pullrequestreview-1234567890):
```

That link is what makes the reply findable on a later run. Without it there is no way
to tell which review a comment answers, and the same review body gets triaged again in
the next round.

## Reading the code under review

Thread positions are recorded against the diff, not against the working tree:

- `line` / `startLine` locate the thread in the **current** head commit.
- `originalLine` / `originalStartLine` locate it where the comment was first made.
- When `isOutdated` is `true`, `line` is frequently `null` because the surrounding
  code has since changed.

`diffHunk` on the first comment shows the code the reviewer actually saw. Compare it
against the file on disk to judge whether the point still applies; do not assume the
reported line number still points at the right code.

Without a local checkout, read the file at the exact head commit instead:

```bash
gh api "repos/cli/cli/contents/pkg/cmd/extension/command.go?ref=$HEAD_SHA" \
  -H "Accept: application/vnd.github.raw"
```

The `raw` accept header returns file content directly. Prefer it over the default JSON
response, whose `content` field is base64 and needs a decoder that differs between the
two shells. Pin `ref` to `headRefOid` rather than the branch name, so the file you read
is the one the thread positions refer to even if the branch moves mid-run.

## Failure modes

**`Could not resolve to a PullRequest`** — wrong owner/repo, usually because the fork
was used instead of the base repository. Re-derive both from the pull request URL.

**`viewerCanResolve: false`** — resolving a conversation requires write access to the
repository. Contributors working from a fork can reply but not resolve. Reply, then
tell the user the thread has to be resolved by a maintainer.

**`viewerCanReply: false`** — the pull request is locked or the thread is on a
repository the token cannot write to. Nothing to do but report it.

**`Resource not accessible by integration`** — the token lacks `repo` scope. Stop and
report; do not fall back to posting a single summary comment, because that scatters
context away from the threads it belongs to.

**Empty `reviewThreads`, non-empty `reviews`** — the reviewers left only summary
bodies. That is a legitimate state, not an error.

**`state` is `MERGED` or `CLOSED`** — the pull request finished while the walkthrough
was in progress. Replies still post and threads still resolve, but pushing to the branch
no longer affects it. Stop and tell the user; the accepted changes probably belong in a
new pull request.

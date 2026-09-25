---
name: park
description: Queue prompts for later without interrupting ongoing work, including planning, grilling, implementation, and autopilot. Use when the user invokes /park or explicitly asks to park a thought for later. Also use when managing an existing parking lot or reaching a work boundary with parked items to revisit.
compatibility: Requires writable session-local artifact storage.
---

# Park a prompt

Keep the conversation's queue in `parking-lot.md` in session artifacts, outside the repository. Leave a reference in existing session notes so later work can find it.

## Enqueue

Save the prompt verbatim with available, relevant context, such as the file or code selection being examined and the current task or question. Keep that context separate from the original text so references like "this method" retain their meaning later.

Assess only relevance and priority, noting them briefly alongside the entry. Leave substantive evaluation and handling until the prompt is dequeued.

Acknowledge briefly and resume the same question or task. Parking a prompt does not interrupt the current work.

## Dequeue

Revisit the queue at relevant topic or work boundaries and before plan approval or task completion. Choose what to take up using relevance, priority, and the user's timing instructions.

Handle the original prompt with its captured context normally in the current workflow. An autopilot can act on a deferred request; questions, clarification, and permissions are handled as they ordinarily would be at this point.

Record the outcome once handled, keeping unfinished items available rather than treating dequeueing as completion.

A bare `/park` shows the queue.

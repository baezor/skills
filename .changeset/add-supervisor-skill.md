---
"mattpocock-skills": minor
---

Add `/supervisor` — work an already-ticketed set to done with a fleet of parallel sub-agents.

- One sub-agent per **frontier** ticket, each in its own git worktree cut from an integration branch. Dispatch recomputes as landings unblock the graph, so parallelism comes from the blocking edges `/to-tickets` already records, not from a phase plan.
- In Claude Code the loop runs as a `Workflow`: the ticket graph is script data; dispatch, serialized landings, redispatch, and parks are encoded rules acting on structured lander verdicts, not mid-run judgment. Harnesses without the tool fall back to direct parallel sub-agent dispatch.
- Landings serialize: re-verify in the worktree, merge, re-run the suite on integration (the semantic-conflict gate), close the ticket. A ticket that fails twice parks as `ready-for-human` with its worktree left in place.
- The supervisor itself never writes feature code — sub-agents carry the `/implement` discipline (`/tdd` inside, `/code-review` before commit) inlined in the dispatch brief.
- Context bloat is designed against on both sides: each ticket's sub-agent starts from zero (the fresh window `ask-matt` prescribes between `/implement` runs, enforced by construction), the supervisor's own window holds the board — never diffs, never full logs — and runs survive context exhaustion, since durable state is the tracker, the worktrees, and the integration branch: a fresh `/supervisor` resumes mid-set.

`ask-matt` re-synced with the supervised path; docs page added.

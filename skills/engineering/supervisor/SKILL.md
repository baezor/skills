---
name: supervisor
description: Work an already-ticketed set to done with a fleet of parallel sub-agents — one worktree per frontier ticket, dispatched as blockers close, landed as each returns.
disable-model-invocation: true
---

# Supervisor

A set of tickets exists — tracer-bullet slices from `/to-tickets`, each declaring its **blocking edges**. The edges make the set a graph, and the graph has a **frontier**: the open, unblocked, unclaimed tickets, all workable at once. This skill runs that parallelism: a **fleet** of sub-agents, one per frontier ticket, each in its own **worktree**, each running `/implement`'s discipline on its slice — dispatched as blockers close, **landed** (verified, merged, closed) as each returns. No set yet? That's `/to-tickets`; supervise after.

**The supervisor never writes feature code.** Two context windows are being defended. Each ticket's sub-agent starts from zero, holding one brief and nothing else — the fresh window you'd otherwise get by clearing context between `/implement` runs, here enforced by construction. And your own window holds the **board** — the graph, the claims, the branch state — never diffs, never logs beyond a failure tail: every line of code, down to a one-line fix, flows through a dispatched sub-agent.

The issue tracker workflow should have been provided to you — run `/setup-matt-pocock-skills` if not.

## Process

### 1. Load the set

Resolve which tickets you're supervising, in order:

1. **The argument names the set** — a `.scratch/<feature>/issues/` directory, a parent issue or spec whose children are the set, a tracker label or milestone, or ticket ids given as a list (`12 14 15`) or a range (`12-18`), in the tracker's own numbering.
2. **No argument** — the set already in this conversation (you may have just published it with `/to-tickets`). Name it and confirm it's the one.
3. **Neither** — ask, listing the candidates you can see: `.scratch/*/issues/` directories, open tickets labelled `ready-for-agent`.

Fetch every ticket's full body — what to build, acceptance criteria, blocking edges, status, assignee.

Build the graph. Edge defects stop the run here, not mid-fleet:

- **An edge leaving the set** — a blocker that isn't a ticket in the set. Already closed: satisfied, move on. Open: the user chooses — pull it into the set, or hold it as an external gate and leave its dependents out of this run. Resolving to nothing at all: ask what it meant.
- **A cycle** — tickets blocking each other can never reach the frontier. Show the cycle; the user re-cuts the edges before you supervise.

Done when every ticket is read and every edge has a ruling: in-set, satisfied, external gate, or corrected.

### 2. Present the dispatch plan

One confirmation, then the run is hands-off until the set drains or something parks. Show, by name rather than bare number:

- **The frontier now, and what each landing unblocks** — the graph read as a schedule.
- **The integration branch**, where landings accumulate. On the default branch, cut `integrate/<set-slug>` from it — reusing a previous run's, not re-cutting — and check it out: the main working tree sits on the integration branch for the whole run. On any other branch, use the branch you're on. Every ticket branch forks from here and merges back here.
- **The fleet cap** — default **3**. Landings serialize regardless, so a bigger fleet mostly deepens the merge queue; raise it only for a wide frontier of truly disjoint slices.
- **Collisions** — two frontier tickets naming the same module will meet again as a merge conflict. Stagger them: dispatch one, hold the other until it lands. A conflict avoided at dispatch is cheaper than one resolved at landing.
- **The verification commands** — suite and typecheck, read from the package scripts; they fill the brief and gate every landing. No suite? The gate is typecheck or build, and the plan says so.

**Resuming a set?** Claims and worktrees a dead session left behind are adopted, not skipped — the plan rules each one: finished work is verified and landed, a stalled attempt is redispatched into its existing worktree. Only a claim the user confirms a live session owns stays untouched.

Require a clean working tree before the first dispatch — loose changes get committed or stashed now.

### 3. Dispatch the frontier

The per-ticket sequence — the workflow's agents execute it, or you do in the fallback — for each frontier ticket, up to the cap:

1. **Claim first** — assign / set status per the tracker doc — before any other work, so concurrent sessions and humans skip it. Expect them: the claim is what keeps everyone off each other's tickets.
2. **Cut its worktree**: `git worktree add ../<repo>-worktrees/<id>-<slug> -b ticket/<id>-<slug> <integration-branch>`. Worktrees share one object store, so this is cheap — but each starts with no installed dependencies. An adopted ticket already has its worktree — reuse it, never re-cut.
3. **Spawn its sub-agent** on the dispatch brief below — `/implement`'s discipline, inlined — placeholders filled from the repo (absolute worktree path, install command from the lockfile, the plan's verification commands).

**Run the fleet as a workflow where the harness has one** — Claude Code's `Workflow` tool; the typed `/supervisor` is your multi-agent opt-in. The graph is the script's data, and this step plus step 4 are its rules, encoded: per ticket, a setup agent claims and cuts (or adopts) the worktree, the ticket's sub-agent works the brief, a lander agent lands it and returns a structured verdict — adopted, finished work skips straight to its lander. Landings serialize; never more than the cap in flight; verdicts — not judgment — drive redispatch, parks, and the frontier recompute. The script doesn't improvise: anything outside its rules parks the ticket or stops the queue, and its return value is the board step 5 reports from. Launch it, follow it with `/workflows` — your window holds the launch and the return, never the loop. No `Workflow` tool in this harness? Run the loop yourself: one `Agent` call per frontier ticket, all in a single message so the fleet runs concurrently (`general-purpose` sub-agent), landing each as it returns.

Done when every frontier ticket is dispatched or holds a written reason (the cap, a collision stagger).

The brief is `/implement`, inlined: a sub-agent can't invoke a user-invoked skill, so the discipline travels in the prompt — while the model-invoked `/tdd` and `/code-review` it drives stay within the sub-agent's own reach.

<dispatch-brief>

You are implementing one ticket in a supervised fleet. Work only inside <worktree-path>, on branch <ticket-branch>.

Install dependencies first (<install-command>) — a fresh worktree has none.

The ticket, verbatim:

<full ticket body, acceptance criteria included>

Discipline — this is /implement's loop: use /tdd where possible, at the seams the ticket implies. Run typechecking (<typecheck-command>) regularly, single test files regularly, and the full suite (<test-command>) once at the end. Then use /code-review against <integration-branch> and act on what it finds. Commit to <ticket-branch>; never push, never open a PR. The supervisor owns every branch but yours, and owns the tracker — leave both alone.

Report back, under 300 words: what you built, how each acceptance criterion is met, full-suite and typecheck status, and anything you discovered that the ticket didn't foresee. The supervisor needs a verdict, not a diary.

</dispatch-brief>

### 4. Land what returns

Landings serialize — the integration branch is the single write point. In the workflow, rules 1–4 are the lander agent's brief and the script acts on its verdict — rule 5, redispatch, and parks belong to the script; in a harness without workflows, run it all yourself. Fill the lander's brief like the dispatch brief: worktree path, acceptance criteria, verification commands, integration branch, the tracker doc's close and park operations — a lander starts from zero too. As each sub-agent reports:

1. **Verify in its worktree.** A report is a claim; re-run the loop — full suite, typecheck, every acceptance criterion checked against behaviour. Read exit codes and failure tails, not full logs: green earns one line on the board; only red earns its output.
2. **Green → merge** the ticket branch into the integration branch. A conflict never reaches the supervisor's window — the lander (or, without a workflow, a fresh sub-agent dispatched into the mid-merge tree) works it with `/resolving-merge-conflicts`, resolved by intent, never aborted, and completes the merge.
3. **Re-run the suite on the integration branch.** Red after a clean merge is a **semantic conflict** — two green branches disagreeing about shared behaviour. One fix agent gets the failing output, in the main working tree, and the suite is re-run behind it; nothing else lands until integration is green again, and red past that one fix stops the queue — report it, don't force it.
4. **Close out**: close the ticket with a one-line comment of what landed, `git worktree remove` its worktree, delete the merged branch.
5. **Recompute the frontier** — a landing is what unblocks. Dispatch the newly unblocked immediately, topping the fleet back up to the cap.

**Red, or a criterion unmet → redispatch once**: same worktree reset hard to the integration branch — keep the attempt only when the failure output says it's nearly right — fresh sub-agent, the failure appended to the brief. A second failure **parks** the ticket — marked `ready-for-human` per the tracker doc (create the label if the tracker lacks it), a comment saying where it stands, worktree and branch left in place so a human continues exactly where the fleet stopped. Whatever a parked ticket blocks stays blocked; report it rather than force it.

**The run outlives your context.** Durable state is the tracker, the worktrees on disk, and the integration branch — closed means landed; a claim with a worktree means an attempt to adopt. Nearing your [smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone), don't push on degraded: land what's back, report where the run stands, and stop — a fresh session's `/supervisor` on the same set adopts the claims and worktrees — the resume path in step 2 — and carries on.

Done when the set is drained: every ticket landed, parked, or blocked only by a park or an external gate; the fleet idle; no worktree left but the parked ones.

### 5. Report

- Every ticket by name: landed with a one-line gist, parked with what the human must do and where its worktree waits, or still blocked — naming the park or external gate holding it.
- The integration branch, its suite status, and the fixed point it grew from.
- Per-ticket reviews saw each slice alone. Suggest a closing `/code-review` of the whole integration branch against that fixed point — the merged whole's first look.

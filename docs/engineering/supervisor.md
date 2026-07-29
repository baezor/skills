Quickstart:

```bash
npx skills add mattpocock/skills --skill=supervisor
```

```bash
npx skills update supervisor
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/supervisor)

## What it does

`supervisor` takes a set of tickets that already declare their **blocking edges** — the artifact [to-tickets](https://aihero.dev/skills-to-tickets) produces — and works it to done with a **fleet** of parallel sub-agents: one per **frontier** ticket, each in its own git worktree, dispatched as blockers close and **landed** (verified, merged, closed) as each returns.

The supervisor never writes feature code. Its own context holds only the board — the graph, the claims, the branch state — and every line of code flows through a dispatched sub-agent with a fresh context sized to one ticket, so the coordinator stays sharp for the whole run instead of silting up with diffs. Where the harness has a workflow runtime (Claude Code), the run itself executes as one: dispatch, serialized landings, redispatch, and parks are deterministic script rules over the ticket graph, acting on structured verdicts — the supervisor's window holds the launch and the returned board, never the loop. Without one, the supervisor runs the same rules through direct sub-agent dispatch.

## When to reach for it

You invoke this by typing `/supervisor` — the agent won't reach for it on its own.

Reach for it when the tickets already exist and you want the whole set worked AFK, in parallel where the edges allow — instead of kicking off [implement](https://aihero.dev/skills-implement) per ticket by hand and clearing context between each one. Point it at whatever names the set — a `.scratch` issues directory, a parent issue, a tracker label or milestone, or a list or range of ticket ids — or invoke it bare in the session where [to-tickets](https://aihero.dev/skills-to-tickets) just published, and it picks that set up. To produce the set in the first place, use [to-tickets](https://aihero.dev/skills-to-tickets); for a single ticket in the session you're in, [implement](https://aihero.dev/skills-implement) alone is the right size.

## Prerequisites

[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must have configured the issue tracker — the supervisor claims, comments on, and closes tickets there. The repo must be a git repo (each dispatch gets a `git worktree`), and the tickets need their blocking edges recorded, which [to-tickets](https://aihero.dev/skills-to-tickets) does by construction.

## The frontier is the schedule

There is no phase plan and no batching. The blocking edges are the only scheduler: any open, unblocked, unclaimed ticket is on the **frontier** and can be dispatched now; every landing recomputes it, and the newly unblocked go out immediately. Parallelism is a property of the graph — a chain supervises fine (it just runs one ticket at a time), and a wide graph saturates the fleet cap on its own.

## One worktree per ticket

Each dispatch gets its own worktree and branch, cut from the integration branch — ticket sub-agents never share a working tree, so a red experiment in one ticket can't poison another. Landing is the mirror move, serialized on the integration branch: re-verify in the worktree (a report is a claim), merge, then re-run the suite on integration — catching the **semantic conflict** two individually-green branches can hide — then close the ticket and remove the worktree.

A ticket that fails twice is **parked**: labelled `ready-for-human`, its worktree and branch left in place, so you continue exactly where the fleet stopped rather than from scratch.

## It's working if

- Tickets close on the tracker, each with a one-line landing comment, while you're away.
- The supervisor's own transcript holds dispatches and landings — no diffs.
- A failed ticket ends parked with `ready-for-human` and a live worktree, never silently dropped.
- A run survives its session: a fresh `/supervisor` on the same set resumes from what the tracker, the worktrees, and the integration branch already record.

## Where it fits

The main chain's last step, industrialised: [grill-with-docs](https://aihero.dev/skills-grill-with-docs) → [to-spec](https://aihero.dev/skills-to-spec) → [to-tickets](https://aihero.dev/skills-to-tickets) produce the graph, then `/supervisor` is the alternative to walking it yourself with [implement](https://aihero.dev/skills-implement) per ticket — the same discipline ([tdd](https://aihero.dev/skills-tdd) inside, [code-review](https://aihero.dev/skills-code-review) before commit), run by the fleet. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.

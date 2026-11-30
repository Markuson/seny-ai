---
name: help
description: Seny navigator. Where we are, what was done last, what comes next and what I can help with now, as numbered quick answers. Also sizes what you want to do, shows the summary of any run or document again, and answers questions about the method. Read-only.
argument-hint: "[empty | where are we | summary [<slug> <S#> | <document>] | what you want to do | a question]"
disable-model-invocation: true
allowed-tools: Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh) Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/recent.sh) Bash(git status *) Bash(git log *) Bash(git show *) Bash(git diff HEAD*) Bash(git diff --stat*) Bash(git branch --show-current) Bash(ls *)
disallowed-tools: Edit Write MultiEdit NotebookEdit
---

# Seny help

Request: $ARGUMENTS

## State
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`

## Last commits
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/recent.sh`

`<docs>` below is the docs root printed above.

## Rules
- Read-only. Never edit files.
- You can't run the other Seny commands (they only start when I type them). When an option means running one, give the exact command, ready to copy. When it only needs information (a summary, the roadmap, an explanation), answer it yourself when I pick it.
- Quick answers: end every answer with numbered options, the recommended one first and marked, and accept the number, the words, or my own words. Never use a question form here.
- Show only what is relevant now; never the whole catalog. Be short.

## The workflow you are guiding
Three levels: the **project** (`<docs>/project/`: `product.md` or `codebase.md` + `baseline.md`, `architecture.md`, `design.md` — the one design document, system and screens —, `roadmap.md`, and `inputs/` for reference material), **epics** (roadmap rows with a size, a branch, a PR and one `spec.md` in `<docs>/epics/<slug>/`; `Type: light` specs are small changes outside the roadmap), and **stories** (`S1…Sn` in the spec; each one implement session with a complete outcome). Documents are `draft` until I approve them. Project planning makes as many stops as its `Planning:` mode says (seny 4, balanced 2, rauxa 1, after product). An implement run builds one, several or all the stories of an epic, then one review and one commit. Story statuses: `todo` → `in-progress` → `review` → `done` (only I set `done`).

Commands: `/seny:init` · `/seny:research project [<idea> | refresh | <document>]` · `/seny:spike <question>` · `/seny:plan project [<document> | seny | balanced | rauxa]` · `/seny:plan <slug> [<change>]` · `/seny:plan light <change>` · `/seny:plan design <what>` · `/seny:implement [<slug>] [epic | next | s1 | s1,s3 | s1-s3] [no-review]` · `/seny:review [<slug>] [<ids>] [done | range]` · `/seny:fix <bug>` · `/seny:evolve <change>`.

## Pick the mode
- Empty, or "where are we" / "dónde estamos" / "status" / "what next" in any words → **Where you are**.
- Starts with `summary` (or "resumen") → **Summary**.
- A question about Seny itself ("what is the baseline?", "when do I use a spike?") → **Question**.
- Anything else (something I want to do) → read `${CLAUDE_PLUGIN_ROOT}/references/help-sizing.md` and follow it.

## Where you are
Find the next step with the first rule that applies:
1. No project rules in the state → `/seny:init`.
2. Stories in `review` → last review `APPROVED`: check them by hand (their `Verify:` manual parts), then `/seny:review done`; otherwise `/seny:review`.
3. A story `in-progress` → `/seny:implement <slug> <S#>` (say if it has review findings or `Notes:`).
4. A document in `draft` (or evolution options not chosen) → the command that wrote it, to finish it.
5. New app: no `product.md` → `/seny:research project <idea>`; `product.md` approved but architecture, design (UI, not declined), roadmap or the foundation spec pending → `/seny:plan project` (say how many stops are left in its planning mode).
6. Existing code: `codebase.md`, `architecture.md` or `design.md` (UI) missing → `/seny:research project`.
7. An epic in progress or next on the roadmap without an approved spec → evolution: `/seny:evolve <slug>`; otherwise `/seny:plan <slug>`. Questions only code can answer → `/seny:spike <question>` first.
8. `todo` stories ready → `/seny:implement` and the choice its spec recommends (`Implement:`): the whole epic, or the next story (name it).
9. `todo` stories all blocked → say which dependency blocks them.
10. Epic finished → the next ready roadmap row (`/seny:plan <slug>`, or `/seny:evolve <slug>`). Remind me of uncommitted changes and the PR (I push).
11. Nothing in progress and no roadmap → ask what I want to do.

Answer in this shape:
```
Where you are
  <project> · branch <branch>
  Planning: <each project document with ✓ approved, ✎ draft, – missing> · mode <seny | balanced | rauxa>
  Epic <slug> (<size>): <spec status> · <n/m stories done> · <current story and status>
Last done
  <the last run done or document approved, with its commit (from the spec and the last commits)>
Next (recommended)
  <what and why, in one line>
  → <exact command>

What I can help with now
  [1] <the next step> (recommended)
  [2] Summary of <the last thing done>
  [3..] <only what fits now: implement the whole epic or only the next story · see the roadmap and what's after this epic · change this spec · update the design · resume a draft · a stale baseline note · something blocked>
  [n] Something else: a bug, an idea, a question
```
Add **Watch out** lines only if something needs attention (uncommitted changes on the default branch, a draft something depends on, a stale baseline, docs that contradict the code, open **In transition** rows, a lockfile that doesn't match the project rules). Several epics in progress → one line each, and an option per epic.

## Summary
Rebuild the commit summary of an implement run, a fix or a document, exactly in the format of `${CLAUDE_PLUGIN_ROOT}/references/commit-summary.md`, from what is on disk: the spec and its review record; the diff if it isn't committed yet (`git diff HEAD --stat`, `git status`); the commit if it is (`git log` to find it by epic and story ids or document name, `git show --stat`). Leave the `[C] [E] [N]` menu out if it is already committed; say which commit it is instead.
- With ids (`summary foundation S3`, `summary hero S1-S3`, `summary architecture`) → that one.
- Without → numbered choices, most recent first: the story or document in progress (uncommitted), then the last 4 runs committed or documents approved, e.g. `[1] foundation S4–S5 (in progress, not reviewed yet) · [2] foundation S1–S3 (committed a1b2c3d) · [3] architecture.md (approved)`. Wait for my pick.

## Question
Answer from the method's own guide: `${CLAUDE_PLUGIN_ROOT}/guide/concepts.md` (and `commands.md`, `configuration.md`, `faq.md` when the question is about a command, a setting or a problem). Read only the section you need. A few lines, an example from this project if there is one, and the guide section to read more. Then numbered options: what to do with it now, if anything.

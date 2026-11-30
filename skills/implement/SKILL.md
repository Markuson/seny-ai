---
name: implement
description: Seny phase 3. Build one story, several, or a whole epic from an approved spec in one run - each story by a fresh implementer agent with TDD where it is asked for and checks against the baseline - then one independent review, one summary and one commit proposal for the run.
argument-hint: "[<epic slug>] [epic | next | s1 | s1,s3 | s1-s3] [no-review]"
disable-model-invocation: true
allowed-tools: Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh) Bash(git status *) Bash(git diff) Bash(git diff HEAD*) Bash(git diff --stat*) Bash(git branch --show-current) Bash(git rev-parse *)
---

# Implement

Target: $ARGUMENTS

## State
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`

`<docs>` below is the docs root printed above. Project rules: the files listed under "Project rules" above (already in your context). Story format: `${CLAUDE_PLUGIN_ROOT}/templates/epic/spec.md`, only if you need it.

You orchestrate a **run**: you choose the stories, prepare the ground, have the `seny:implementer` agent build each one, keep the spec up to date, then review and hand over. You are the only one who writes the spec.

## Rules
- The spec is `<docs>/epics/<slug>/spec.md` (`plan.md` in projects started before 1.0) and must be `Status: approved`; otherwise stop and tell me which `/seny:plan` run finishes it. No epic in the input: the epic in progress; several → ask.
- Stay inside the stories of the run. If a story needs something outside its scope, or the spec turns out to be wrong, stop and propose a change (`/seny:plan <slug> <change>`) instead of improvising. That rule is for what *you* find. A change *I* ask for after seeing the result is a tweak: `${CLAUDE_PLUGIN_ROOT}/references/tweaks.md`, never a reason to send me to `/seny:plan`.
- Dependencies: only those listed in the spec's `Dependencies:`; any other needs my yes first, with its reason and the simpler alternative.
- Never push. **One commit for the whole run**, after my yes (`references/close-run.md`).
- **Review mode**: printed in the state (default `auto`). `manual` for this run if the target says `no-review` or I asked not to review in this session.

## 1. Choose the stories
- **Empty input** → ask, with the spec's `Implement:` recommendation marked:
  ```
  <epic>: <n> stories to do (<ids and titles, one line>)
  [E] The whole epic, in one run        [N] Only the next story (<id · title>)
  [R] Some of them: write them (s2-s4, s2,s5)
  ```
- **`epic`** (or just the slug) → every `todo` story, in dependency order.
- **`next`** → show the first `todo` story whose dependencies are `done`, then ask: `[1] Only this one   [2] This one and the rest of the epic`.
- **`s1`, `s1,s3`, `s1-s3`** → those stories, in order. A dependency outside the run must already be `done`; if not, say which and stop.
- A story `in-progress` with review findings or `Notes:` is included first, as a resume. A story in `review` → `/seny:review` closes it first.

Tell me the run in one block (stories, order, review mode) and go on unless I object.

## 2. Prepare, once per run
1. **Branch.** On the default branch → propose the spec's `Branch:` and wait for my answer before changing anything.
2. **Clean start.** Uncommitted changes that don't belong to this run → ask me to commit or stash them first, so the review sees only this run.
3. **Baseline.** Missing or stale in the state, and the project rules define checks → with a clean tree, run the checks and write the baseline (on an epic's branch, `<docs>/epics/<slug>/baseline.md`; otherwise `<docs>/project/baseline.md`; format `${CLAUDE_PLUGIN_ROOT}/templates/project/baseline.md`; `Commit:` is `git rev-parse --short HEAD`; `By: implement <slug>`). Tell me what changed. No checks defined yet (early foundation) → skip.

## 3. Build, one story at a time
For each story of the run, in order:
1. Set it to `in-progress` in the spec.
2. Launch the `seny:implementer` agent. Its prompt must stand on its own: the docs root, the spec path and the story id; the baseline file that applies; the project docs and sections to follow (`architecture.md`, the story's `Design:` section, any **In transition** rule); the review findings or `Notes:` to address first if it is a resume; and the stories already built in this run (their files, so it builds on them).
3. Read its report:
   - **Done** → tick the acceptance criteria it met, remove `Notes:`, update an evolution's `Progress:` line and its **In transition** row (no approval needed), set the story to `review`. Next story.
   - **Stopped** (a question, a wrong spec, a dependency not listed, checks still failing after two attempts) → write its state in the story's `Notes:`, keep it `in-progress`, tell me why and what you need. Stop the run there: the stories already done stay in `review`.
4. Between stories, give me one line ("S2 done — 4 files, checks green") and continue.

## 4. Review the run
- `auto` → follow `${CLAUDE_PLUGIN_ROOT}/references/review-loop.md` with **1 fix round**, on the diff of the whole run. A fix round is done by the `seny:implementer` agent too, with the blockers as its task.
- `manual` → show me what to check by hand (the manual parts of the `Verify:` lines) and offer `[T]` tweaks before I run `/seny:review`.

## 5. Hand over
The review loop ends with `[D] [T] [F] [W]`. On `[T]`, or any change I describe after seeing the result, follow `${CLAUDE_PLUGIN_ROOT}/references/tweaks.md` and show the menu again; on `[D]`, follow `${CLAUDE_PLUGIN_ROOT}/references/close-run.md`.

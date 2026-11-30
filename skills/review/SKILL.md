---
name: review
description: Seny phase 4. Have the independent seny reviewer check the stories in review (one implement run), record the findings in the spec, and close the run (with my approval) or send stories back to in-progress. Also closes a run that was already approved.
argument-hint: "[<epic slug>] [story ids] [done | git range, if already committed]"
disable-model-invocation: true
allowed-tools: Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh) Bash(git status *) Bash(git diff --stat*) Bash(git diff --name-only*) Bash(git log *)
---

# Review

Input: $ARGUMENTS

## State
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`

`<docs>` below is the docs root printed above.

When the review mode is `auto`, `/seny:implement` already ran the reviewer. Use this command to review again after manual changes, to review a git range, to review in `manual` mode, or to close an approved run.

## Rules
- You do not review the code yourself and you do not fix findings. The `seny:reviewer` subagent reviews; you orchestrate, record and ask. The exception is a **tweak**: a change I ask for after seeing the result, at the hand-over → `${CLAUDE_PLUGIN_ROOT}/references/tweaks.md`.
- Only I can move a story to `done`.

## Steps
1. **Find the run**: the story ids in the input, or every story with status `review` in the epic. None → tell me and stop.
2. **Just closing?** If the input says `done` and the last recorded review covering those stories is `APPROVED`: follow `${CLAUDE_PLUGIN_ROOT}/references/close-run.md` and stop. If it isn't `APPROVED`, tell me and review it instead.
3. **What to review**: by default the uncommitted changes (`git diff HEAD` plus untracked files). If I gave a git range, use that instead.
4. Follow `${CLAUDE_PLUGIN_ROOT}/references/review-loop.md` with **0 fix rounds**.

# Review loop

Shared by `/seny:implement` (when the review mode is `auto`), `/seny:review` and `/seny:fix`. It reviews **a run**: every story `/seny:implement` built in one go, as one diff. You orchestrate and record; the `seny:reviewer` subagent judges. You never review the code yourself: the author doesn't grade their own homework.

The caller tells you how many **fix rounds** you may run: `/seny:implement` auto → 1, `/seny:fix` → 2, `/seny:review` → 0.

## 1. Launch the reviewer
Launch the `seny:reviewer` subagent. It has not seen this conversation, so its prompt must stand on its own:
- The docs root, the spec path and the story ids of the run. For a fix (no spec): the bug as the acceptance criterion — "<expected behaviour>; the reproduction test fails without the fix and passes with it" — and "scope means nothing changed beyond what the fix needs".
- What to diff, as an exact command: by default `git diff HEAD` plus the untracked files from `git status --porcelain`; or the git range I gave.
- Which project docs exist (`architecture.md`, `design.md`) and which baseline applies (the epic's, if the state shows one, else the project's).
- That it must follow its checklist and its output format exactly.

## 2. Record the result
Under the last story of the run in the spec (for a fix, in chat only):
```markdown
- Review <YYYY-MM-DD> (<stories of the run>): <APPROVED | CHANGES REQUESTED>
  - [ ] [blocker] path/file.ts:42 — <problem> → <fix>
  - [ ] [should] ...
```
Leave nits out of the spec; mention them in chat. Story ids are `S1`, `S2`… within the epic.

## 3. Fix round (only if the caller allows one)
On **CHANGES REQUESTED** with fix rounds left:
1. Fix each blocker. If it is a bug, first write a test that reproduces it and fails. Mark it `[x]`.
2. Never fix a `should` without my yes. Never edit a characterization test to make it pass.
3. Re-run the checks against the baseline, then launch the reviewer again as a **re-review** and record it (step 2). A re-review prompt adds to step 1: the findings of the previous review, word for word; that it must verify each blocker is really fixed, review only the files touched by the fixes, and run the tests plus any check that failed before, without redoing the full checklist; and that it reports new problems only if the fixes introduced them.

Still CHANGES REQUESTED when no rounds are left → stop.

## 4. Hand over to me
- **CHANGES REQUESTED** → set the stories with blockers to `in-progress`. Show me the blockers and the `should` findings. Next: `/seny:implement <those story ids>` (a fix round).
- **APPROVED** → the stories stay in `review`. Show me the verdict, the `should` findings, and one checklist merging the manual parts of their `Verify:` lines (what I should check by hand). Then:
  ```
  [D] Done: close the run   [T] Tweak something (or just write it)   [F] Fix a should first   [W] Wait, I'll check it by hand first
  ```
  `D` → follow `${CLAUDE_PLUGIN_ROOT}/references/close-run.md`. `T`, or any change I describe after seeing the result → follow `${CLAUDE_PLUGIN_ROOT}/references/tweaks.md`, then this menu again. `F` → set the stories involved `in-progress`; next is `/seny:implement <those story ids>`. `W` → stop; later `/seny:review done` closes it.
- In both cases:
  - If the reviewer proposed E2E tests, show the proposal and ask whether to run or write them. Do nothing with E2E until I decide.
  - If it flagged an undocumented architecture or design change, ask whether to record it in the project docs or treat it as a finding.
  - **Learning loop:** if a finding of the same kind already appears in an earlier review in this spec, propose one rule for the project rules (`CLAUDE.md`) that would have prevented both. Write it only after my yes.

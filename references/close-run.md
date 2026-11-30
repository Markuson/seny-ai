# Closing an implement run

Run only after I confirm that the stories of a run (one or several, now in `review`) are done. Shared by `/seny:implement` and `/seny:review`.

0. **A tweak first?** Any change I ask for after seeing the result → `${CLAUDE_PLUGIN_ROOT}/references/tweaks.md`, then back here.
1. **A `should` first?** If I want a `should` finding fixed before closing, set the stories it touches to `in-progress` and stop. Next: `/seny:implement <those story ids>`.
2. **Status.** Set every story of the run to `done`.
3. **Epic finished?** If every story in the spec is now `done`:
   - Check that every app-wide change the spec approved is reflected in `architecture.md` / `design.md`; update them if I agree.
   - The roadmap status needs no edit: the state derives it from the spec.
   - Evolution (`Type: evolution`): search the code to confirm the old pattern is really gone, then propose removing its **In transition** row and describing the target as the current architecture. Update `architecture.md` after my yes.
   - **Pull request:** propose a title and a body from the spec, ready to paste: the goal, the stories (id and title), decisions, checks vs baseline, the manual checks from the `Verify:` lines, and what stayed out of scope. Remind me that pushing and opening the PR are mine.
4. **Commit.** The commit summary, run form (`${CLAUDE_PLUGIN_ROOT}/references/commit-summary.md`), with its `[C] [E] [N]` menu: **one commit for the whole run**, message per `${CLAUDE_PLUGIN_ROOT}/references/commits.md`, including the code, the tweaks and the doc updates of steps 2–3. Never push.
5. **Next.** Remaining `todo` stories → `/seny:implement` (it asks how many). Epic finished → the next roadmap row whose dependencies are `done`: an evolution → `/seny:evolve <slug>`, any other epic → `/seny:plan <slug>`. Suggest `/clear` before it: the docs carry the state.

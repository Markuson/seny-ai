# Tweaks

Shared by the hand-over of `/seny:implement` and `/seny:review` (`references/review-loop.md`), and by any session where I ask for a change after seeing a result. A **tweak** is my decision after seeing the result: it is not the spec being wrong, so there is nothing to stop for. My decision becomes the new truth, and the docs follow it.

## 1. Classify, in one line
- **Tweak**: visual, copy, spacing, layout, order, naming, or a small behaviour detail inside what the run (or the story) already builds. No new data, screen, dependency, external service or permission. Say "Tweak: <what>" and go on.
- **Scope change**: a new behaviour that needs its own acceptance criteria, another area of the code, or any risk signal (data model, auth, payments, personal data, a new screen or flow, a new dependency or service). Say why in one line, then:
  - no risk signal → `[A] Apply it anyway and record it in the spec · [P] Plan it first (/seny:plan <slug> <change>)`;
  - a risk signal → `/seny:plan <slug> <change>` only.

## 2. Apply it
Directly, in this session: it is small. Follow `architecture.md` and the tokens and components of `design.md`, as any story does. Stay inside what I asked: no clean-up on the side.

## 3. Check it
- Run the checks against the baseline. A new failure → fix it (two attempts), else tell me and stop.
- **Review**: none when the tweak is only visual, copy or styling. When it touches logic (conditions, data handling, state, routing), launch `seny:reviewer` as a re-review of just the tweak: the change I asked for as its acceptance criterion, the files it touched, the tests and any check that failed before. One fix round.

## 4. Sync the docs, automatically
In the same step, without asking:
- `design.md`: the screen, component or token the tweak changed (`#screen-hero` → "headlines centred as a block").
- The spec: an acceptance criterion it contradicts is rewritten, ending with `(changed after seeing it, <YYYY-MM-DD>)`; a stale `Approach:` bullet is corrected. Never touch review records.
- Record it under the last story of the run (or the story it touches, if the run is closed): `- Tweak <YYYY-MM-DD>: <what, in a few words>`.

Tell me in one line what changed in the code and in the docs.

## 5. Back to where we were
- **Run still open** (stories in `review`): show the hand-over menu again. The tweaks go into the run's summary and its one commit.
- **Run already committed** (stories `done`): the stories stay `done`. Commit summary in its fix form (`references/commit-summary.md`), message per `references/commits.md`: `fix: <what> (<epic> <S#>)`.

**After the fifth tweak** in the same run (count the `Tweak` lines), add one line: so many changes after seeing it may mean the design or the spec missed something; `/seny:plan design <what>` or `/seny:plan <slug> <change>` would settle it. A suggestion only: keep applying tweaks if I go on.

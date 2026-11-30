# spec.md

Format for `<docs>/epics/<slug>/spec.md`: the **one** document of an epic (a roadmap row: one deliverable capability, one branch, one pull request). It says what gets built now and how it's checked; everything app-wide lives in the project documents and is pointed to, never repeated. About a page, plus its stories.

```markdown
# <Epic name>

Status: <draft | approved (YYYY-MM-DD)>
Size: <S | M | L>
Branch: `<type>/<slug>`
Type: <epic | evolution | light — omit for an epic>
Implement: <epic | story by story> — <one line: why, from the epic's risk>

## Goal
<2–3 lines: what we deliver and for whom>

## Scope
- In: <capability> — <why>
- Out: <capability> — <why, and where it goes instead>

## Codebase
<Required for existing code, optional for a new app. What exists and what to reuse, where new code plugs in (`path/file.ts:42`), which areas have no tests (characterization tests first), what's fragile.>

## Changes on top of the project docs
<Only what this epic adds; point to sections, never restate them. "none" if nothing.>
- Architecture: <new modules, routes, entities, boundaries — `architecture.md#…`>
- Design: <screens it builds — `design.md#screen-…`; new screens or components it adds to design.md (pending my yes)>
- Dependencies: <new package — why — rejected: our own script / platform API / existing dependency; or "none">

## Decisions
- <decision taken for this epic> — <why> (rejected: <alternative>)

## Open questions
<only if any; mark the ones only a spike can answer>

## Stories

#### S1 · <story title> — `todo`
- Story: As a <role>, I want <action>, so that <benefit>. (Omit for purely technical stories.)
- Acceptance criteria:
  - [ ] <observable, checkable outcome>
- Approach:
  - <how to build it, anchored to `path/file.ts:42` or a symbol: what to extend, what to add, which pattern to follow>
- Files: <expected files or areas>
- Tests: `tdd` | `after` | `none` — <what to test>
- Verify: auto — <the tests or commands that prove it> · manual — <steps to check it by hand: screen, device, data>
- Design: <`../../project/design.md#screen-…` — UI stories only>
- Depends on: <story ids, or —>
- Notes: <written by /seny:implement only when a story stops half-way: done so far, decisions taken, next step>

## Spike findings
<added by /seny:spike>
```

Review results are appended under the last story of each implement run:
```markdown
- Review <YYYY-MM-DD> (S1–S3): <APPROVED | CHANGES REQUESTED>
  - [ ] [blocker] path/file.ts:42 — <problem> → <fix>
  - [ ] [should] ...
```

## Story size

A story is **one implement session with a complete, checkable outcome**: a meaningful increment for the user or the project, usually half a day to a day of work. There is no limit to how many stories an epic has; there is one on how small or big each one is:

| Signal | Too small | Right | Too big |
|---|---|---|---|
| Acceptance criteria | 1–2 | 3–8 | more than 8 |
| Areas of the code | — | 1–2 related | 3 or more unrelated |
| Approach bullets | 1 | 2–5 | more than 5 |
| Expected change | one file or a few lines | several files in one area | half the app |
| Manual check | nothing to see on its own | one visible or checkable result | several unrelated things |

- **Merge** two small stories when they are the same kind of work (same patterns and components), are checked the same way, carry the same risk and dependencies, and together make one outcome you can describe in one sentence ("the top of the home page").
- **Don't merge** when one has logic or risk and the other doesn't, when they depend on different things, or when the result can't be described in one sentence.
- **Split** a story that is too big along its outcomes, never into layers ("the API" and "the UI").

## Other rules
- Ids are `S1`, `S2`… within the epic; elsewhere `<slug> S2`. Statuses, exactly: `todo`, `in-progress`, `review`, `done`.
- Prefer vertical slices. The first story leaves a thin end-to-end slice running.
- Tests: `tdd` for logic (business rules, state, validation, data transformations, hooks, utilities, API handlers); `after` for UI and wiring; `none` for configuration, styling, docs. Changing untested existing code starts with characterization tests, whatever the mode.
- Approach: concrete enough that `/seny:implement` can start in a fresh context without re-exploring. Skip only for trivial stories.
- Verify: the automatic part is what the reviewer checks; the manual part is what I check before saying `done`.
- Acceptance criteria are outcomes I can check, not tasks ("the form shows an error when the email is invalid", not "add validation").
- Implement: `epic` when the stories are low risk and well understood; `story by story` when the epic touches auth, payments, personal data, a migration or code without tests.
- Light specs (`Type: light`) are small changes outside the roadmap: Status, Branch, Goal, Scope and their stories.
- Evolutions (`Type: evolution`) add the sections in `templates/epic/evolution.md`.

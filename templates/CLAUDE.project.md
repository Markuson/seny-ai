# CLAUDE.md

Project-specific rules. Personal defaults (language, git, stack, TypeScript, testing) live in `~/.claude/CLAUDE.md`; anything here overrides them.

## Project
<!-- 2–3 lines: what this is, for whom, and what matters most. -->

## Stack
- <Astro | Next.js (App Router) | React Native + Expo | ...> + TypeScript
- <styling>
- <data layer / backend>
- Deploy: <target>

## Commands
- Package manager: <pnpm | the project's own, if different>
- `<dev>` — dev server
- `<lint>` · `<typecheck>` · `<test>` — compared against the baseline before a story goes to review
- `<build>` — production build
- `<e2e>` — <Playwright | Maestro | none>

## Product rules
<!-- Rules the reviewer treats as blockers. -->
- <e.g. Never invent data: unknown values are shown as unknown.>

## Repo conventions
<!-- Detected by /seny:init. They override the personal defaults. -->
- Commits: <the format seen in git log, with 2 real examples; if the history has no clear convention: "Seny format">
- Branches: <naming seen in the repo>
- PRs: <template or rules>

## Seny
- Seny docs: `docs`
- Seny review: auto
- Seny language: chat es · repo en
- `<docs>/project/` is app-wide: `product.md`, `codebase.md`, `baseline.md`, `architecture.md`, `design.md` (the one design document: system and screens), `roadmap.md`. `inputs/` holds reference material: read a file there only when a document points to it. Read `architecture.md` before changing structure, state or boundaries, and `design.md` before UI work.
- `<docs>/epics/<slug>/spec.md` is one epic (a roadmap row: one branch, one PR): its stories and what it adds to the project docs. The spec is the source of truth; if the code you find contradicts it, stop and propose a change. A change I ask for after seeing the result is a **tweak**, not a contradiction: apply it, run the checks, and update `design.md` and the spec to match. Only new behaviour, data, screens or dependencies go through `/seny:plan`.
- Documents are `draft` until I approve them; nothing builds on a draft. `/clear` between runs.
- Story statuses: `todo` → `in-progress` → `review` → `done`. Only I move stories to `done`. One `/seny:implement` run (one, several or all stories) = one review = one commit, made by me or after my yes.
- Only new check failures block: `baseline.md` lists the old ones. Untested code gets characterization tests before it changes.
- Areas **In transition** in `architecture.md`: new code uses the target pattern, never the old one.
- App-wide doc changes only after my yes. Not sure what's next: `/seny:help`.

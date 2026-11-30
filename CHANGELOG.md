# Changelog

All notable changes to Seny. Versions follow [semver](https://semver.org/): while Seny is `0.x`, minor versions may change commands or document formats.

## [1.1.0] — 2026-11-30

Changing your mind after seeing it is quick.

### Added
- **Tweaks** (`references/tweaks.md`): a change you ask for after seeing the result (layout, spacing, copy, order, a small behaviour detail) is applied on the spot instead of sending you back to `/seny:plan`. The checks run; a tweak that touches logic gets a quick re-review of just that change, a visual or copy one none. `design.md` and the spec are synced automatically (a contradicted criterion is rewritten and marked `(changed after seeing it, <date>)`), and a `- Tweak <date>: …` line is recorded. A scope change is told apart in one line, with `[A]` apply and record or `[P]` plan (planning only, with a risk signal). After five tweaks in a run, Seny suggests reviewing the design or spec, without blocking.
- `[T] Tweak` in the hand-over of `/seny:implement` and `/seny:review`, and a "Tweaks after seeing it" section in the run's summary. A **Tweak** track in `/seny:help`.

### Changed
- The project rules tell a change *you* ask for after seeing the result (a tweak) apart from the code contradicting the spec (stop and propose a change). Refresh the `## Seny` lines from `templates/CLAUDE.project.md`.
- A tweak after its run was committed gets its own commit, type `fix`: `fix: center hero headlines as a block (hero S1)`.

## [1.0.0] — 2026-11-30

Seny 1.0: more agile, same essence. Spec-driven, on a token diet, and you own the commits and the pull requests.

### Added
- **Planning modes** for a new app (`references/planning.md`): at the hand-over of `product.md` (or `codebase.md`), Seny measures the project's complexity (roles, platforms, data, risk, integrations, open decisions, open questions), writes it under `## Complexity`, and recommends **seny** (4 stops after the product), **balanced** (2) or **rauxa** (1). The choice is recorded as `Planning:` and `/seny:plan project` follows it; `/seny:plan project seny | balanced | rauxa` switches it.
- **One design document**, `<docs>/project/design.md` (`templates/project/design.md`): system, navigation map, every screen (`screen-<name>`, with the epic that builds it, states and copy), flows and accessibility. Designed once for the whole MVP; optional HTML mockups in `<docs>/project/mockups/`. `/seny:plan design <what>` updates it.
- **One spec per epic**, `<docs>/epics/<slug>/spec.md` (`templates/epic/spec.md`): goal, scope, a `Codebase` section (required on existing code), changes on top of the project docs (architecture, design, dependencies), decisions, open questions, stories, review records and spike findings, plus an `Implement:` recommendation (whole epic or story by story).
- **Story size by signals**: 3–8 acceptance criteria, one or two related areas, 2–5 approach bullets. Smaller stories get a merge proposal, bigger ones a split proposal (`[M] [P] [K]`). No cap on stories per epic; an epic's size is planning depth.
- **Implement scopes**: `/seny:implement` (asks `[E]` epic · `[N]` next · `[R]` range), `epic`, `next` (asks `[1]` only this · `[2]` this and the rest), `s3`, `s1,s3`, `s1-s3`.
- **`seny:implementer` agent** (`agents/implementer.md`): builds one story with a clean context (characterization first, TDD, checks vs baseline), never edits the spec, never commits, and stops instead of guessing. The run orchestrates one agent per story and keeps only their reports.
- **Languages**: `/seny:init` asks the chat language and the repo language, written as `- Seny language: chat es · repo en`. Tool-read words stay in English.
- `/seny:init` checks the **design skills** you have and lists the missing ones that would help, with their install commands.
- `references/close-run.md`: closing a run (stories done, epic finished, PR text, one commit, next step).

### Changed
- **One review, one summary and one commit per implement run**, whatever the number of stories. Commit suffix `(hero S1–S3)` or `(about S1, S3)`, a body line per story, the type of the highest row. Commits stay yours: Seny proposes, and commits only on `[C]`.
- `/seny:research` is **project-level only** (`project [<idea> | refresh | codebase | architecture | design]`). An epic's research lives in its spec's `Codebase` section.
- `/seny:plan <slug>` writes `spec.md` in one run, as deep as the size (S short, M full, L full after a deeper interview). No more two-pass plans or `shape approved`.
- `/seny:evolve` writes its `spec.md` in two runs: options (`Status: options chosen`), then stories.
- `/seny:spike` writes findings into the epic's `spec.md` (or `product.md` when project-wide).
- `/seny:review` reviews a run and records `- Review <date> (<stories>): …` under its last story; `done` closes the run.
- `/seny:help`: next steps by spec and design, planning mode in the "Where you are" block, implement scopes, summaries per run.
- The state reads `spec.md` (and still `plan.md` in old epics), and `design.md` (and still `design-system.md`).
- The roadmap's size table is planning depth (S/M/L), without story counts.
- README, guides and the example project rewritten for 1.0.

### Removed
- **Colla mode** (`/seny:plan colla`, `references/colla.md`, `Seny parallel:`, the `Parallel:` line and worktree listing in the state). Parallel work may come back later, in a different form.
- **Rauxa mode as an option per document** (`all`, `references/rauxa.md`): replaced by the rauxa planning mode.
- Epic `research.md`, `plan.md` and `design.md`; project `design-system.md`; `references/close-story.md` (now `close-run.md`).

### Migrating from 0.x
In a project already using Seny, ask Claude Code to:
1. Rename each `<docs>/epics/<slug>/plan.md` to `spec.md`. Fold its `research.md` into it (the code findings into `## Codebase`, spike findings into `## Spike findings`), and its `design.md` into the project `design.md` as `screen-<name>` sections, linked from the stories with `Design: ../../project/design.md#screen-<name>`. Rename `## Key decisions` to `## Decisions` and `## Architecture changes` to `## Changes on top of the project docs`. Add `Implement: <epic | story by story> — <why>` under `Branch:`.
2. Rename `<docs>/project/design-system.md` to `design.md`, add a `## Navigation map` and a `## Screens` section, and change `Design system:` to `Design:` in `architecture.md`.
3. Add `## Complexity` and `Planning: <mode> (chosen <date>)` to `product.md` (or record it once planning is done: it's only read while planning).
4. In the project rules: remove `- Seny parallel: …`, add `- Seny language: chat <code> · repo <code>`, and refresh the `## Seny` lines from `templates/CLAUDE.project.md`.
5. Remove the worktrees left by Colla mode once their epics are merged (`git worktree remove …`).

The state keeps reading `plan.md` and `design-system.md`, so nothing breaks if you migrate later.

## [0.8.0] — 2026-11-26

Commits that look the same every time, and epics that move in parallel.

### Added
- **Fixed commit format** (`references/commits.md`): the repo's convention if `/seny:init` recorded one, else `<type>: <description> (<epic> <S#>)`, with the type chosen by rule (feature, refactor, chore, test, fix, docs). Every command that commits uses it; `/seny:init` writes the chosen convention into the project rules.
- **Colla mode** for epics (`references/colla.md`, `/seny:plan colla`): when two or more roadmap epics are ready at once, Seny creates a branch and a git worktree for each and hands you the commands to open a Claude Code session in each one. Offered when an epic closes and in `/seny:help`.
- `Seny parallel: suggest | off · max N` in the project rules (default `suggest · max 2`).
- The state shows `Parallel:` when epics are ready at once, the other worktrees, and the current epic.

### Changed
- **The roadmap has no status column**: the state derives each epic's status from its plan (`todo` / `in-progress` / `done`). Old roadmaps with the column still work; it is ignored.
- **Epic baselines**: on an epic's branch, implement and fix record the baseline in `<docs>/epics/<slug>/baseline.md`, so parallel epics never conflict over it.
- The personal rules template points to Seny's commit format for Seny projects.

## [0.7.0] — 2026-11-20

Faster when you want it, clearer when you come back.

### Added
- **Rauxa mode**: write a whole plan, a whole epic or the whole project in one run, with one interview and one review (`[R]` at the start of a run or at a hand-over, or `all`: `/seny:plan project all`). Hard-to-reverse decisions are still asked, it stops instead of inventing, everything stays draft until approved, and an approved batch is one commit. `references/rauxa.md`.
- **Commit summary** before every commit (story, fix, spike, document, Rauxa batch): what changed, decisions taken, the review, and what you should review by hand and where. Built from git and the plan, in the chat. `references/commit-summary.md`.
- **Quick answers** at decision points: `[S]`/`[R]` when a run starts, `[A] [C] [Q] [R]` at a hand-over, `[D] [F] [W]` after a review, `[C] [E] [N]` at a commit. The interview keeps Claude Code's question form.

### Changed
- **`/seny:help` rewritten**: with no arguments (or "where are we") it shows where you are, the last thing done, the recommended next step and numbered options for what it can help with now. `summary` rebuilds the commit summary of any story or document, with a numbered picker. Questions about the method are answered from the guide. Request sizing moved to `references/help-sizing.md`, loaded only when needed.
- `scripts/recent.sh`: the last commits, for help.

## [0.6.1] — 2026-11-13

### Fixed
- Dependencies were only checked at implement and review time, so plans could fill `Approach` bullets with packages unchallenged. Now plans and the architecture list every new package with its reason and the simpler alternative rejected (own script, platform API, existing dependency); the self-check enforces it; implement installs only what the plan lists; the reviewer blocks unlisted packages.
- The personal rules template has a minimal-dependencies rule (moved from the stack template, where it only applied when planning a new app).

## [0.6.0] — 2026-11-12

Lessons from the first real project: smaller documents, cheaper runs, tighter rails, and tests for Seny itself.

### Added
- **Size guide** for every document (typical sizes, never limits): a clearly longer draft comes with the reason and a choice (keep, move raw material to `<docs>/project/inputs/`, or trim named parts); nothing is cut without your say.
- **Epic notes** in the roadmap: up to three lines per epic, so a size-S plan reads its row and notes instead of the whole product document.
- Interview answers are saved in the draft after each round; an interrupted interview resumes.
- `tests/run.sh` (guard, state snapshot, repo lint) and a CI workflow on Linux and macOS.
- `Type: light` for plans outside the roadmap.

### Changed
- The guard also blocks `git` called by path (`/usr/bin/git push`) and the GitHub CLI commands that push (`gh pr create`, `gh pr merge`, `gh repo sync`).
- Branches: project documents on the default branch; an epic's first document creates the epic's branch. The default-branch warning only shows when there is epic work.
- `/seny:evolve` takes two runs instead of three: approving the research is choosing the option.
- The second review after a fix round is a cheaper **re-review** of the findings and the files the fixes touched.
- The state snapshot prints compact roadmap rows (no goals).
- Questions use the `AskUserQuestion` tool when available.

## [0.5.0] — 2026-11-12

Planning gets the weight it deserves: one document at a time, epics with sizes, and the agile three levels.

### Changed
- **Project → epics → stories.** "Features" are now **epics**: one roadmap row, one folder (`<docs>/epics/<slug>/`), one branch, one pull request. Plans are a flat list of stories `S1…Sn`; there are no epics inside a plan any more. Story ids elsewhere are `<slug> S2`.
- **Sizes.** Every roadmap row has a size (S 1–3 stories, M 4–8, L more) that decides how much planning the epic gets: S is a plan only, M is research then plan, L is research then a plan in two passes (shape, then stories), or a split.
- **One document per run.** Research, plan and evolve write a single document through a shared loop (`references/document-loop.md`): an interview in rounds with recommended answers, a draft, a self-check, your review, changes, approval, a commit proposal and the next command after `/clear`. The depth of the interview follows the weight of the document.
- **Document status.** Every document carries `Status: draft` until approved (`shape approved` between the passes of a large plan). Nothing builds on a draft; `/seny:implement` requires an approved plan; the state snapshot shows every status and size.
- New-app planning runs in order: `product.md` → `architecture.md` → `design-system.md` → `roadmap.md` → the foundation plan (two passes). Existing code: `codebase.md` + `baseline.md` → `architecture.md` → `design-system.md`.
- After the architecture is approved, `/seny:plan project` fills the Stack, Commands and Product rules placeholders of the project rules.
- Plans never restate `architecture.md`: they name the sections they rely on.
- Templates moved to `templates/epic/`; the roadmap gained a `Size` column.
- `/seny:help` routes by document status and epic size.
- Docs, README and the example project updated to the new structure.

### Migrating from 0.4
Rename `<docs>/features/` to `<docs>/epics/`, turn `#### E1-S2 ·` headings into `#### S<n> ·` (one flat list per plan), add `Status:` lines to the documents you already approved, and a `Size` column to the roadmap.

## [0.4.0] — 2026-11-10

Documentation: everything Seny does, explained, with a real example.

### Added
- `guide/concepts.md`: tracks, documents, the anatomy of a story, statuses, the baseline (with a worked example), characterization tests, reviews, spikes, evolutions, design, shared and private mode, the state snapshot, context hygiene and a glossary.
- `guide/commands.md`: every command with what it reads, writes, asks and stops on.
- `guide/configuration.md`: personal rules, stack defaults, project rules, review mode, commits, permissions, the safety hook, private mode, monorepos, companion skills, several machines.
- `guide/faq.md`: frequent questions and troubleshooting.
- `examples/poc-a-poc/`: a small app halfway through its second feature, with every document Seny writes and stories in every status.

### Changed
- README rewritten: clearer title and pronunciation, statuses table, install and update, links to the guide and the example.
- `/seny:implement` resumes an `in-progress` story that has neither notes nor findings by reading the diff.
- `/seny:plan` Change mode can remove `todo` stories.
- Design skill name corrected to `vercel-react-native-skills`.

## [0.3.0] — 2026-11-10

The RPI loop gets tighter: plans carry the how, review runs on its own, and rauxa gets a sandbox.

### Added
- `/seny:spike <question>`: answers one technical question with throwaway code on a `spike/<slug>` branch, time-boxed, and writes the findings into the feature research. The only command allowed to write disposable code.
- **Automatic review**: `/seny:implement` runs the independent reviewer itself and does one round of fixes for blockers. Switch it off per project (`- Seny review: manual`) or per run (`no-review`). Only the human still moves a story to `done`.
- Story fields: `Approach:` (how to build it, anchored to `file:line`), `Verify:` (automatic and manual checks) and `Notes:` (hand-over when a story stops half-way and the context gets `/clear`ed).
- `/seny:plan <slug> <change>`: Change mode, updates a plan without touching stories that already started.
- `/seny:review <id> done`: closes an approved story without reviewing again.
- Closing a feature proposes a PR title and body from the plan. Repeated review findings lead to a proposed project rule (learning loop).
- `references/review-loop.md` and `references/close-story.md`: one procedure shared by implement, review and fix.
- `templates/stack.example.md` → `~/.claude/seny/stack.md`: stack choices for new apps, read only by `/seny:plan project`.

### Changed
- Project docs split: `product.md` (new app), `codebase.md` (existing code) and `baseline.md` replace the two-format `project/research.md`. The baseline records its commit.
- `state.sh` tells whether the baseline is current or stale (recorded on another line of history, or other people's work came in since), and prints the review mode. `implement` and `fix` re-record a stale baseline before changing code. The last `foundation` story records an all-green one.
- Templates: one file per document (`templates/project/`, `templates/feature/`); the plan format moved out of the plan skill into `templates/feature/plan.md`.
- `/seny:help`: work in flight comes first, a Spike track, roadmap rows typed `feature` or `evolution` (evolutions point to `/seny:evolve`), and a declined design system is remembered (`Design system:` line in `architecture.md`).
- `implement` and `fix` ask to commit or stash unrelated changes first, so each review sees one story.
- `fix` offers to record the same mistake found elsewhere as tech debt in `codebase.md`.
- Smaller always-loaded files: the project `CLAUDE.md` template went from 3.3 KB to 1.9 KB, the personal one from 7.2 KB to 3.3 KB.
- Skill descriptions shortened for the `/` menu.

## [0.2.0] — 2026-11-10

Robustness: what Seny promises is now enforced, not just requested.

### Added
- `hooks/hooks.json` + `scripts/guard.sh`: a `PreToolUse` hook that blocks `git push` everywhere (opt out with `SENY_ALLOW_PUSH=1`) and keeps the `seny:reviewer` agent read-only (no file tools, no mutating Bash commands). Plain bash, no `jq` needed.
- `/seny:init` proposes the project's check commands for `.claude/settings.local.json` so checks run without permission prompts, and makes sure that file stays out of git.
- Private mode loads `.seny/CLAUDE.md` in every session through a `CLAUDE.local.md` import (both excluded with `.git/info/exclude`).
- Reviewer runs with `effort: high` and a `color` in the transcript.

### Changed
- `scripts/state.sh` rewritten: runs from the git root (works from any subfolder), shows the default branch and warns when you are on it, finds the docs root in `CLAUDE.md`, `CLAUDE.local.md` or `.seny/CLAUDE.md`, prints when the baseline was recorded, and lists only open work: one line per open feature with story counts, finished features collapsed into one line, only stories that are not `done`.
- Skills no longer assume pnpm: check commands come from the project rules, and the plugin only pre-approves read-only git commands.
- Narrower pre-approvals: `git branch *` and `git diff *` replaced with read-only forms.
- `/seny:help` can no longer edit files (`disallowed-tools`).
- Stack-specific test rules (no snapshots, query by role, no `any`) moved out of the reviewer: it applies the rules in your `CLAUDE.md` files, which it already inherits.

## [0.1.0] — 2026-11-04

First version: 8 skills (`init`, `research`, `plan`, `implement`, `review`, `fix`, `evolve`, `help`), the `reviewer` agent, project and feature templates.

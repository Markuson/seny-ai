# Command reference

Every Seny command, with the same shape each time: how to call it, when to use it, what it reads and writes, what it asks you, and where it stops. For the ideas behind them, see [concepts](concepts.md).

All commands start by reading the [state snapshot](concepts.md#the-state-snapshot), and none of them ever pushes. `<docs>` means your docs root: `docs/` or `.seny/`. Research and plan write through the [document loop](concepts.md#the-document-loop): questions (saved as you answer), draft, your review, approval, commit proposal, and the next command after a `/clear`. A new app's planning makes as many stops as its [planning mode](concepts.md#planning-modes). Project documents are written on the default branch; an epic's spec on its own branch.

| Command | One line |
|---|---|
| [`/seny:init`](#seny-init) | Set Seny up in a project |
| [`/seny:research project …`](#seny-research-project) | Understand the product or the existing code |
| [`/seny:spike`](#seny-spike) | Answer one technical question with throwaway code |
| [`/seny:plan project`](#seny-plan-project) | Architecture, design, roadmap and foundation spec, in the stops of the planning mode |
| [`/seny:plan <slug> …`](#seny-plan-feature) | An epic's spec (as deep as its size), a change to it, a light change, or a design update |
| [`/seny:implement`](#seny-implement) | Build one, several or all stories of an epic, with one review and one commit |
| [`/seny:review`](#seny-review) | Review again, or close an approved run |
| [`/seny:fix`](#seny-fix) | Fix a bug outside any spec |
| [`/seny:evolve`](#seny-evolve) | Change how the app is built, step by step |
| [`/seny:help`](#seny-help) | Where am I, what was done, what next, summaries, how much process, questions |

---

<a name="seny-init"></a>

## `/seny:init`

**Usage:** `/seny:init [notes about the project]`

**Use it when** you start using Seny in a project, new or existing. Once per repo.

**Reads:** existing instructions (`CLAUDE.md` at any level, `AGENTS.md`, `.claude/`, `README.md`, `CONTRIBUTING.md`, decision records), every `package.json` and its scripts, the lockfile, `git log` (commit style), branches, PR template, CI workflows, and the design skills you have installed.

**Asks you, in one batch** (with the question form):
- **Languages**: the one Seny talks to you in (questions, summaries, menus) and the one it writes to the repo in (documents, code comments, commit messages). Defaults from your personal rules. The words tools read (`Status:`, story headings, section titles) stay in English.
- Shared docs (`docs/`, committed) or private docs (`.seny/`, invisible to git).
- Your package manager, only if the lockfile doesn't match the one in your personal rules.
- To confirm the detected stack, commands and conventions (the repo's conventions win over yours), and the commit format.
- In a monorepo with different stacks: a `CLAUDE.md` per package?
- Review mode: `auto` (recommended) or `manual`.
- For apps with UI: which **design skills** would help and are missing, each with its install command. Installing is yours.

**Writes:**
- Shared: `CLAUDE.md` from the template (or a `## Seny` section appended to yours, shown first), with `- Seny language: chat es · repo en`; `docs/project/` and `docs/epics/` with a `.gitkeep`.
- Private: `.seny/CLAUDE.md`, `.seny/project/`, `.seny/epics/`, a one-line `CLAUDE.local.md` that loads it, and both excluded in `.git/info/exclude`.
- Optionally: your check commands in `.claude/settings.local.json` (merged, shown first, kept out of git), and `~/.claude/CLAUDE.md` / `~/.claude/seny/stack.md` from the templates if you don't have them.

**Never:** overwrites existing content, or migrates anything (package manager, tooling, folders). Things worth changing become candidate epics.

**Next:** `/seny:research project` (existing code) or `/seny:research project <your idea>` (new app).

---

<a name="seny-research-project"></a>

## `/seny:research project …`

**Usage:**
- `/seny:research project <idea>`: a new app (no application code yet) → `product.md`.
- `/seny:research project`: an existing codebase → its next pending document.
- `/seny:research project <document>`: that document (`codebase`, `architecture`, `design`).
- `/seny:research project refresh`: do the project docs still match the code?

Research is project-level only. An epic's research happens inside its spec (`/seny:plan <slug>`), in the `Codebase` section.

You can pass a file instead of (or with) the idea: `/seny:research project docs/inputs/brief.md`. Long reference material (an old version's inventory, content to migrate, a pasted brief) is stored in `<docs>/project/inputs/` and linked, not copied into the document.

**New app → `product.md`**, with the full interview: vision, users, core needs with priorities, MVP in and out, constraints, references, risks, assumptions and open questions. It's the document everything else builds on, so it takes as many rounds of questions as it needs. At the hand-over it measures the **complexity**, writes it under `## Complexity`, recommends a [planning mode](concepts.md#planning-modes) and records your choice as `Planning:`. Next: `/seny:plan project`.

**Existing code →** one document per run, in this order:
1. **`codebase.md` + `baseline.md`**: four Explore subagents in parallel (stack and structure, data and backend, UI, quality); runs your checks and records the baseline; then `codebase.md` (conventions in practice, coverage map, debt with `file:line`, fragile areas). Asks only what the code can't answer.
2. **`architecture.md`**, as it is, with real versions.
3. **`design.md`**, if there's UI: the system and the screens that really exist; if there's no coherent system, it says so.

Never overwrites an existing `product.md`. When the last one is approved: `/seny:plan project` for a roadmap, `/seny:plan <slug>` for an epic, or `/seny:evolve <change>`.

**Refresh →** compares the project docs with the code now, re-runs the checks, measures the real progress of every **In transition** row, and lists the differences ("document says / code does", with `file:line`). Updated documents go back to `draft` and through your review.

**Never:** writes code, proposes solutions, or presents assumptions as facts.

---

<a name="seny-spike"></a>

## `/seny:spike`

**Usage:** `/seny:spike <question> [for <epic slug>]`

**Use it when** a decision depends on something only code can show: can this library, SDK, device or API do X, and how well.

**Steps:**
1. Frames the question: what each answer would change, the evidence that will settle it, a time box (default: this session), the slug and branch. **Waits for your yes.**
2. Creates `spike/<slug>` from your current branch (asks you to commit or stash first if there are uncommitted changes).
3. Tries the smallest code that answers. For hardware or devices, gives you exact steps and asks for the output.
4. Asks you: keep the code (committed on the spike branch as `spike: <question>`, never merged) or discard it. Then switches back.
5. Writes `## Spike findings` in the epic's `spec.md` (or in `product.md` when the question is project-wide): answer (yes / no / partly / unknown), evidence, what was tried, consequences for the spec, where the code lives.

**Never:** merges spike code, installs anything globally, or guesses a result it couldn't run.

**Next:** `/seny:plan <slug>`.

---

<a name="seny-plan-project"></a>

## `/seny:plan project`

**Usage:** `/seny:plan project [architecture | design | roadmap | foundation | seny | balanced | rauxa]`

Without a document name it writes what's pending, grouped as the `Planning:` line of `product.md` says. Naming `seny`, `balanced` or `rauxa` changes the mode from now on.

**New app** (requires `product.md` approved):
1. **`architecture.md`**: chooses the stack from `~/.claude/seny/stack.md` (or the plugin's example) with a full interview on everything hard to reverse. After approval, fills the Project, Stack, Commands and Product rules placeholders of your project `CLAUDE.md` (shown to you first).
2. **`design.md`**, if there's UI: asks whether to do it now; on yes, loads your design skills, offers **two visual directions**, then writes the system, the **navigation map** and **every MVP screen** (states, copy, responsive), each naming the epic that builds it. Offers `[H]` HTML mockups in `<docs>/project/mockups/`. On no, records `Design: declined` in `architecture.md` so nobody asks again.
3. **`roadmap.md`**: the MVP split into **epics** (one branch and one PR each), every one with a type, a **size** (S, M or L: planning depth), a goal and dependencies; `foundation` first. It asks you about the order and the sizes, and writes up to three lines of **epic notes** per epic.
4. **`epics/foundation/spec.md`**: the foundation's stories. Its last story records an all-green `baseline.md`. Its scope lists capabilities, never the stack again.

| Mode | Runs |
|---|---|
| seny | 1 · 2 · 3 · 4, each on its own |
| balanced | 1 · then 2 + 3 + 4 together |
| rauxa | 1 + 2 + 3 + 4 together |

When the foundation spec is approved: "Planning is done." Next: `/clear`, then `/seny:implement`.

**Existing code** (requires `codebase.md` and `architecture.md` approved): only `roadmap.md`, with the epics you want plus the debt items and evolutions you choose, each sized. No foundation.

---

<a name="seny-plan-feature"></a>

## `/seny:plan <slug> …`

**Usage:**
- `/seny:plan <slug>` (or empty: the epic in progress, else the next ready roadmap epic): **Epic mode**.
- `/seny:plan <slug> <change>`: **Change mode**, for a spec that already exists.
- `/seny:plan light <change>`: **Light mode**, outside the roadmap.
- `/seny:plan design <what>`: **Design update**, new or changed screens in `design.md`.

**Epic mode** writes `<docs>/epics/<slug>/spec.md`, as deep as the epic's size:

| Size | Reads | Questions |
|---|---|---|
| S | the roadmap row, its epic notes and what they point to | 0–1 rounds |
| M | the relevant project docs and the code it touches | 1–2 rounds |
| L | the same, with a deeper interview (or a proposal to split) | 2+ rounds |

If the epic isn't on the roadmap, it proposes a slug, a size and a one-line goal, and asks whether to add it. The spec has a goal, scope (in and out, with reasons), a **Codebase** section on existing code (what exists, what to reuse, which tests surround it, with `file:line`), changes on top of the project docs (architecture, design, dependencies, each asked before writing), decisions with rejected alternatives, open questions, and a **flat list of stories** `S1…Sn`: acceptance criteria, `Approach` anchored to the code, `Files`, `Tests`, `Verify`, `Design` (the screen in `design.md`), `Depends on`. Each story is checked against the [size signals](concepts.md#story-size), with merge or split proposals. It ends with an `Implement:` recommendation (the whole epic, or story by story, and why), and suggests a spike instead of planning around a guess. After approval the epic shows as `in-progress` (derived from the spec); next is `/clear`, then `/seny:implement`.

**Change mode:** updates the spec (add, split, merge, reorder, edit or remove `todo` stories; scope, decisions) without touching stories that already started: their status, criteria, review records and ticks are history. The spec goes back to `draft` until you approve the change.

**Light mode:** for a clear change in a few files with no data model, auth, external service or new screens. Reads only the code the change touches and writes a short spec (`Type: light`, a story or two, no roadmap row) with a quick review. Stops and suggests an epic if it turns out bigger.

**Design update:** adds or changes screens, components or tokens in `design.md` (and its mockups, if you want), and back to `draft` until you approve it.

**Never:** writes code, or resets the status of a story that isn't `todo`. Challenges anything over-engineered and prefers the boring option.

---

<a name="seny-implement"></a>

## `/seny:implement`

**Usage:** `/seny:implement [<epic slug>] [epic | next | s1 | s1,s3 | s1-s3] [no-review]`

| Scope | Builds |
|---|---|
| (empty) | Asks: `[E]` the whole epic · `[N]` the next story · `[R]` a range. The spec's `Implement:` recommendation comes first. |
| `epic` | Every `todo` story of the epic |
| `next` | Asks: `[1]` only the next ready story · `[2]` it and the rest |
| `s3` · `s1,s3` · `s1-s3` | Those stories, in dependency order |

Add the slug when you're not on the epic's branch (`/seny:implement streaks s2`). `no-review` skips the automatic review for this run. The spec must be approved.

**Steps:**
1. **Chooses the stories.** `todo` ones start; `in-progress` ones with review findings get a fix round, findings first; with `Notes:`, they resume from them. `review` or `done` ones are skipped and named. A dependency outside the run and not done → warns and waits.
2. **Prepares once.** On the default branch, proposes the spec's branch and waits. Uncommitted changes that aren't this run's → asks you to commit or stash them, so the review sees one run. A missing or stale baseline is re-recorded on a clean tree.
3. **Builds each story** with a fresh **`seny:implementer`** agent: it reads the story's `Approach`, `Files`, `Verify` and `Design`, `architecture.md` (and the rule for new code of any area **In transition**), `design.md` for UI, and the baseline; writes characterization tests first on untested code; builds per the `Tests` mode (`tdd`: red, shown to fail for the right reason → green → refactor; `after`; `none`); runs the checks against the baseline (only new failures block; two attempts, then it stops). It reports back; the run updates the spec (ticks, status → `review`, `Notes` removed, evolution progress). If an implementer stops, the run stops there, with `Notes:` under that story.
4. **Review** (mode `auto`): one [review](concepts.md#reviews) for the whole run, one fix round by the implementer, then a cheaper re-review of just the fixes. Mode `manual`: tells you to run `/seny:review`.
5. **Hands over** the run's summary: per story what changed and the verdict, checks vs baseline, and one merged list of what to check by hand. Then `[D] Done · [T] Tweak · [F] Fix a should · [W] Wait`. Any change you describe after seeing the result is a [tweak](concepts.md#tweaks): applied, checked, `design.md` and the spec synced, and back to this menu.

When you say yes, it [closes the run](#closing-a-run).

**Never:** goes outside a story's scope on its own (it proposes a spec change instead; your tweaks are different), adds a dependency without asking, edits a characterization test to make it pass, marks a story `done`, or commits without your yes.

---

<a name="seny-review"></a>

## `/seny:review`

**Usage:** `/seny:review [<epic slug>] [<ids>] [done | git range]`

**Use it when:**
- the review mode is `manual`;
- you changed code by hand after the automatic review and want a fresh look;
- the work is already committed: pass a git range (`main..HEAD`);
- you only want to close a run that was already approved: `/seny:review done` (or `/seny:review streaks S2 done`).

**Steps:** finds the stories (the ids, or every one in `review`), works out the diff (uncommitted changes plus untracked files, or your range), launches `seny:reviewer`, records the result under the last story of the run (nits stay in chat), and hands over:
- **CHANGES REQUESTED** → those stories back to `in-progress`; next is `/seny:implement <ids>`.
- **APPROVED** → shows the `should` findings and the manual checks, and asks whether the stories are done; `[T]` tweaks are welcome here too.
- Either way: E2E tests proposed by the reviewer are shown and wait for your decision; undocumented architecture changes are offered for the project docs.

**Never:** reviews code itself or fixes anything.

<a name="closing-a-run"></a>

### Closing a run

When you confirm "done" (here or at the end of `/seny:implement`):
0. A last tweak? Applied first, then back here.
1. If you want a `should` fixed first, its story goes back to `in-progress`.
2. The stories become `done`.
3. If the whole epic is done: approved app-wide changes are checked in the project docs (the roadmap shows the epic as `done` on its own), evolutions get their **In transition** row retired (after checking the old pattern is gone), and you get a **PR title and body** ready to paste.
4. The commit summary, with **one commit** for the run in the [fixed format](configuration.md#commits), and `[C] [E] [N]`: you commit, or Seny does on `[C]`.
5. Next: `/seny:implement` for the remaining `todo` stories, or the next roadmap row after a `/clear`: `/seny:plan <slug>`, or `/seny:evolve <slug>` for an evolution.

---

<a name="seny-fix"></a>

## `/seny:fix`

**Usage:** `/seny:fix <what happens, what should happen, steps, error or log>`

**Use it when** there's a bug outside any spec with a local cause. For a bug in a story that isn't done, use `/seny:implement <slug> <id>` instead.

**Steps:**
1. Restates the bug (actual vs expected). Asks for anything missing to reproduce it.
2. Proposes a `fix/…` branch if you're on the default branch; asks to commit or stash unrelated changes.
3. Refreshes a missing or stale baseline.
4. **Reproduces** it: characterization tests if the code has none, then a test that fails because of the bug, shown to fail for the right reason. If it can't be a unit or integration test, gives you manual steps and proposes an E2E test.
5. Explains the **root cause** in 2–3 lines with `file:line`.
6. Applies the **minimal fix**.
7. Runs the checks against the baseline.
8. **Looks around** for the same mistake elsewhere; offers to record what it finds as debt in `codebase.md`.
9. **Review** by `seny:reviewer` (up to two fix rounds).
10. Reports the root cause and the same pattern elsewhere, then the commit summary (`fix: …`) with `[C] [E] [N]`.

**Stops and escalates** if the cause is bigger than a fix (a design flaw, a migration, auth, many modules): it recommends `/seny:plan light` or a new epic.

**Never:** hides the error (empty catch, optional chaining over something that should exist, a sleep for a race) or refactors what the bug doesn't need.

---

<a name="seny-evolve"></a>

## `/seny:evolve`

**Usage:** `/seny:evolve <what to change> | <evolution slug>`

**Use it when** you want to change how the app is built without changing what it does. An evolution is an epic with `Type: evolution`; it takes two runs.

**Run 1, research and options:** reads `architecture.md` (no second evolution on an area already in transition), `codebase.md` and the baseline; measures the footprint, what depends on it and how well it's tested; for upgrades, reads the official migration guide and changelog and lists the breaking changes that affect your code. Writes the evolution's `spec.md` with 2–3 options (effort, risk, reversibility; "do nothing for now" when it's real) and a recommendation. **Choosing one** records it as `Chosen:` and sets `Status: options chosen`.

**Run 2, stories** (`/seny:evolve <slug>`): adds the stories to the same `spec.md` through the document loop: characterization tests first, measurable steps with `Progress:` lines, cleanup stories last. Then proposes the **In transition** row and the decision record for `architecture.md`, and a row in the roadmap, each written after your yes.

**Redirects you** if it's really new behaviour (an epic for the roadmap), a tiny safe change (`/seny:plan light`), or depends on something only code can show (`/seny:spike`).

**Next:** `/clear`, then `/seny:implement <slug>`. Implement keeps the transition's progress up to date.

---

<a name="seny-help"></a>

## `/seny:help`

**Usage:** `/seny:help [where are we | summary [<slug> <ids> | <document>] | what you want to do | a question]`

Read-only. It can't run other commands for you (they only start when you type them), so options that need one come with the exact command to copy; options that only need information it answers itself.

**Empty, or "where are we" in any words:**

```
Where you are
  marcuson.dev · branch feature/foundation
  Planning: product ✓ architecture ✓ design ✓ roadmap ✓ · mode balanced
  Epic foundation (M): spec approved · 3/5 stories done · S4 in progress
Last done
  foundation S1–S3 — done, committed 2h ago (a1b2c3d)
Next (recommended)
  S4 · Tailwind 4, theme tokens and Fira Code — resume from its Notes
  → /seny:implement foundation s4-s5

What I can help with now
  [1] Continue S4 and S5 (recommended)
  [2] Summary of the last run (S1–S3)
  [3] See the roadmap and what comes after foundation
  [4] Change the foundation spec
  [5] Something else: a bug, an idea, a question
```

Only what fits right now is offered. It checks, in order: setup missing, a story in `review`, a story `in-progress`, a document in `draft`, the next pending project document, an epic without an approved spec, the next ready stories, blocked stories, the next roadmap epic. It also warns about a stale baseline, drafts something depends on, docs that contradict the code and open transitions.

**`summary`:** rebuilds the [commit summary](concepts.md#quick-answers-and-commit-summaries) of a run, fix or document from git and the spec. With ids (`summary foundation S1-S3`, `summary architecture`) it goes straight there; without one it offers the recent ones as numbered choices.

**Something you want to do:** sizes it (Direct, Tweak, Fix, Spike, Light, Epic S/M/L, Evolve or Project), says why in one line, and gives the steps, with the first one as option `[1]`.

**A question about Seny** ("what's the baseline?"): answers from this guide, briefly, pointing to the section to read more.

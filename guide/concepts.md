# Concepts

How Seny thinks, one idea at a time. If you only read one page after the README, make it this one.

- [The big picture](#the-big-picture)
- [Project, epics and stories](#project-epics-and-stories)
- [Tracks: how much process](#tracks-how-much-process)
- [Planning modes](#planning-modes)
- [The document loop](#the-document-loop)
- [Implement runs](#implement-runs)
- [Tweaks](#tweaks)
- [Quick answers and commit summaries](#quick-answers-and-commit-summaries)
- [The documents](#the-documents)
- [Anatomy of a story](#anatomy-of-a-story)
- [Story size](#story-size)
- [Statuses and who moves them](#statuses-and-who-moves-them)
- [The baseline](#the-baseline)
- [Characterization tests](#characterization-tests)
- [Reviews](#reviews)
- [Spikes](#spikes)
- [Evolutions and "In transition"](#evolutions-and-in-transition)
- [Design](#design)
- [Existing code (brownfield)](#existing-code-brownfield)
- [Shared and private mode](#shared-and-private-mode)
- [The state snapshot](#the-state-snapshot)
- [Context hygiene](#context-hygiene)
- [Glossary](#glossary)

---

## The big picture

Seny turns "build me X" into a short chain of documents, each one small enough to read in a few minutes:

```
idea or problem
   │
   ▼
project docs ──▶ spec.md (one per epic) ──▶ implement run ──▶ one review ──▶ "done" ──▶ one commit
 product · architecture · design · roadmap      (1…n stories, each by a fresh agent)
```

Two rules hold everything together:

1. **The documents are the memory, not the chat.** Every command starts by reading the documents and ends by updating them. That's why you can `/clear` between runs, switch machines, or come back next week.
2. **Every phase has one job.** Research understands. Plan decides. Implement builds. Review judges. You approve and commit. Nobody does someone else's job: research doesn't propose solutions, the implementer doesn't approve its own work, the reviewer doesn't fix code.

Documents live at two levels: **project** (`docs/project/`, true for the whole app, as long as the app lives) and **epic** (`docs/epics/<slug>/spec.md`, one piece of work, building on the project docs and never repeating them).

---

## Project, epics and stories

Seny follows the usual agile hierarchy, with three levels and nothing in between:

```
Project   product.md · architecture.md · design.md · roadmap.md
 └── Epic    one roadmap row = one spec.md = one branch = one pull request
      └── Story   a complete outcome, built with others in a run or alone
           └── (tasks: the bullets of its Approach)
```

| Level | What it is | Typical size | Documents |
|---|---|---|---|
| **Project** | The whole app and its MVP | weeks to months | `product.md` (or `codebase.md` + `baseline.md`), `architecture.md`, `design.md`, `roadmap.md` |
| **Epic** | A deliverable capability users see (`i18n`, `contact form`, `streaks`) or a technical block (`foundation`, `launch`) | days, up to ~2 weeks | `docs/epics/<slug>/spec.md` |
| **Story** | A vertical slice that works end to end and is worth reviewing on its own | half a day to a day or two | inside its epic's `spec.md`, as `S1`, `S2`… |

A spec is a **flat list of stories**, as many as the epic needs. If its stories need grouping, it's really two epics: split it on the roadmap. Evolutions (architecture migrations) are epics too, with `Type: evolution`.

### Sizes

Every roadmap row has a size. It's **planning depth**, not a story count:

| Size | Spec |
|---|---|
| **S** | Short: goal, scope, the stories. At most one quick round of questions. Reads its roadmap row and epic notes, not the whole product document. |
| **M** | Full: the code it touches, decisions with the alternatives rejected, stories with their approach. One or two rounds of questions. |
| **L** | Full, after a deeper interview. Seny will usually suggest splitting it instead. |

If a spec turns out bigger or smaller than its size, Seny says so and proposes resizing the row or splitting the epic.

---

## Tracks: how much process

Not every change deserves the full cycle. Seny's tracks go from "just do it" to "let's think about the whole app":

| Track | Typical examples | What you get | Commands |
|---|---|---|---|
| **Direct** | Fix a typo, change a copy text, bump a patch version | Nothing from Seny. Claude just does it. | none |
| **Tweak** | "Now that I see it, centre the headlines" | The change, the checks, and `design.md` and the spec synced to it | none: just say it |
| **Fix** | "The cart crashes when it's empty" | A failing test that reproduces the bug, the root cause, a minimal fix, an independent review | `/seny:fix` |
| **Spike** | "Can `react-native-ble-plx` reconnect in the background on Android?" | A time-boxed experiment on a throwaway branch and written findings | `/seny:spike` |
| **Light** | "Add a 'sort by date' option to the list" (outside the roadmap) | A tiny spec (`Type: light`, a story or two, no roadmap row), then the normal implement and review loop | `/seny:plan light` |
| **Epic** | "Families can share habits" | A roadmap row with a size and a `spec.md` as deep as that size | `/seny:plan <slug>` → `/seny:implement` |
| **Evolve** | "Move server state from Redux to TanStack Query" | Options, a migration strategy, stories that keep the app working | `/seny:evolve` |
| **Project** | A new app, or adopting Seny in an existing repo | Product or codebase research, architecture, design, roadmap, the foundation spec, in the stops of its planning mode | `/seny:init`, `/seny:research project`, `/seny:plan project` |

**Risk signals** move any change up to at least an **Epic** of size M, however small it looks: data model changes or migrations, auth or permissions, payments or personal data, a new external service, a new screen or flow, undecided requirements, changes across many modules, untested legacy code, and anything hard to reverse.

Not sure? `/seny:help <what you want>` sizes it for you, explains why in one line, and picks the safer track when it hesitates.

Tracks also escalate on their own. `/seny:fix` stops if the root cause turns out to be a design flaw. `/seny:plan light` stops if the change needs a new data model. `/seny:evolve` tells you when what you described is really new behaviour, an epic for the roadmap.

---

## Planning modes

A new app's planning (after `product.md`) can be slow and careful or fast, and Seny helps you pick. At the hand-over of `product.md` (or `codebase.md` for existing code) it measures the project's **complexity** from what research found:

| Signal | Low | High |
|---|---|---|
| Roles | one | several, with permissions |
| Platforms | one | web + mobile, or several apps |
| Data | a few entities | many, with relations and history |
| Risk | none | auth, payments, personal data, minors, offline |
| Integrations | none | external services, devices, hardware |
| Hard decisions still open | none | framework, database, hosting… undecided |
| Open questions | none | many that change the design |

It writes the signals and a level (low, medium, high) into `product.md` under `## Complexity`, recommends a mode, and you choose:

| Mode | Stops after `product.md` | Recommended for |
|---|---|---|
| **Seny** `[S]` | 4: architecture · design · roadmap · foundation spec | high |
| **Balanced** `[C]` | 2: architecture alone · then design + roadmap + foundation spec | medium |
| **Rauxa** `[R]` | 1: all together | low |

Your choice is recorded as `Planning: balanced (chosen 2026-11-30)`, and `/seny:plan project` follows it from then on. You can switch any time with `/seny:plan project seny | balanced | rauxa`.

A grouped run keeps its helmet on:

- It says what it will write before starting, and runs **one interview** for the whole group.
- Hard-to-reverse decisions (framework, database, auth, hosting, new dependencies) are always asked, never assumed.
- If writing a later document raises a question that changes it, Seny stops and asks instead of inventing.
- Everything stays `draft` until you approve it, in **one hand-over**; changing a document others build on updates those too.
- One commit for the group: `docs: plan marcuson.dev (design, roadmap, foundation spec)`.

---

## The document loop

Every planning run, alone or grouped, goes through the same loop:

```
read the approved documents it builds on
   │
   ▼
interview ──▶ draft ──▶ "review <file>" ──▶ changes? ──yes──▶ edit ──┐
(question form)                  ▲                                  │
                                 └──────────────────────────────────┘
                                              │ approved
                                              ▼
              Status: approved ──▶ commit proposal ──▶ "/clear, then <next command>"
```

- **The interview is real.** It uses Claude Code's question form: you tick one answer per question, with Seny's recommendation first, or write your own. Rounds of up to four questions, grouped by topic. It stops when what's still unknown wouldn't change the document.
- **The depth follows the weight.** `product.md` and `architecture.md` for a new app get as many rounds as they need: everything builds on them. A size-S spec gets one round or none. Existing-code documents only ask what the code can't answer.
- **Every document has a status**: `Status: draft` until you approve it, then `Status: approved (2026-11-12)`. Nothing builds on a draft: if `product.md` isn't approved, `/seny:plan project` stops and says so.
- **Answers are saved as you go.** After each round they're written into the draft, so a session that dies mid-interview resumes where it stopped.
- **Documents are as long as they need to be, and no longer.** Each has a typical size as a guide, never a limit. Seny never cuts a decision to fit it. When a draft comes out clearly longer, it tells you why and lets you choose: keep it, move raw material (inventories, content to migrate, pasted briefs) to `docs/project/inputs/`, or trim named parts.
- **Specs live on the epic's branch.** Project documents are written on the default branch; an epic's spec creates its branch (after asking).
- **A self-check runs before you see it**: observable criteria, a `Verify` on every story, story sizes, valid dependencies, an explicit Scope Out, nothing restating `architecture.md`. Your review goes to what matters.
- **Approval ends the run**: Seny proposes a commit for the document and tells you the next command. `/clear` before it: the next run starts with a clean context and reads this one from disk.

For a new app in seny mode, the whole planning looks like this, one run (and one review) per line:

| # | Command | Writes |
|---|---|---|
| 1 | `/seny:research project <idea>` | `product.md`, with its complexity and your planning mode |
| 2 | `/seny:plan project` | `architecture.md` (and fills the Stack and Commands of your project rules) |
| 3 | `/seny:plan project` | `design.md`: system, navigation map, every MVP screen, if there's UI |
| 4 | `/seny:plan project` | `roadmap.md`, with every epic sized |
| 5 | `/seny:plan project` | `epics/foundation/spec.md` |
| → | | "Planning is done. Next: `/clear`, then `/seny:implement`" |

In balanced mode, lines 3–5 are one run; in rauxa mode, lines 2–5. `/seny:plan project` always picks what's pending; you can also name a document (`/seny:plan project roadmap`). For existing code, `/seny:research project` does the same with `codebase.md` + `baseline.md`, then `architecture.md`, then `design.md`, and `/seny:plan project` writes the roadmap.

After that, each epic is one run: `/seny:plan <slug>` writes its `spec.md`.

---

## Implement runs

`/seny:implement` builds the stories you choose in **one run**:

| You type | It builds |
|---|---|
| `/seny:implement` | Asks: `[E]` the whole epic · `[N]` the next story · `[R]` a range |
| `/seny:implement epic` | Every `todo` story of the current epic |
| `/seny:implement next` | Asks: `[1]` only the next story · `[2]` it and the rest |
| `/seny:implement s3` · `s1,s3` · `s1-s3` | Those stories |

Add an epic slug first if you're not on its branch (`/seny:implement streaks s2`), and `no-review` to skip the automatic review. Each spec ends with an `Implement:` line recommending the whole epic or story by story (when a story is risky enough to deserve a stop of its own); the menu puts that choice first.

A run goes like this:

1. **Prepare once**: the epic's branch, a clean start, a fresh baseline if it's stale.
2. **Build each story** in dependency order, each by its own **`seny:implementer` agent** with a clean context: it reads the spec, the story's `Approach` and the files it needs, writes characterization tests first if the code is untested, does red-green-refactor where there's logic, and runs the checks against the baseline. It never edits the spec, never commits. If it can't finish without guessing, it stops and says what it needs; the run stops there, with `Notes:` to resume from.
3. **Review once**: the reviewer looks at the whole run. Blockers get one round of fixes (by the implementer again), then a re-review.
4. **Hand over**: one summary for the run, with a section per story and one merged checklist of what to check by hand. You [tweak](#tweaks) what you want different, then say "done".
5. **One commit**, which you make (or tell Seny to): `feature: hero section with call to action (hero S1–S3)`, with a line per story in the body.

Because each story runs in its own agent, the main conversation stays small: it only holds the reports. Ten stories cost about the same context as two.

---

## Tweaks

You read the design, approved it, and still, once the hero is on screen, you want the headlines centred as a block instead of right-aligned. That's not the spec being wrong: it's **your decision after seeing it**, and it should be quick.

At the hand-over (`[T]`, or just write it), or any time later, describe the change in your own words. Seny says in one line how it reads it:

- **Tweak** (layout, spacing, copy, order, naming, a small behaviour detail inside what was built): applied on the spot, the checks run, and the docs follow you automatically: the screen in `design.md`, any acceptance criterion it contradicts (rewritten, marked `(changed after seeing it, <date>)`), and a `- Tweak <date>: …` line under the story. A tweak that's only visual or copy gets no review; one that touches logic gets a quick re-review of just that change.
- **Scope change** (new behaviour that needs its own criteria, another area, data, a new screen or dependency): Seny explains why and offers to apply it anyway and record it in the spec, or to plan it with `/seny:plan <slug> <change>`. With a risk signal (data model, auth, payments…), planning is the only way.

Tweaks before the commit go into the run's summary and its one commit. A tweak after the run was committed gets its own: `fix: center hero headlines as a block (hero S1)`. After five tweaks in one run, Seny mentions that the design or the spec may have missed something, and keeps going if you do.

---

## Quick answers and commit summaries

At decision points Seny offers short lettered or numbered choices, so you answer with one key (or in your own words):

```
[A] Approve   [C] Changes (or just write them)   [Q] Ask me more questions
```

The interview itself is different: it uses Claude Code's question form, where you tick an answer per question.

Before **every commit** (a run, a fix, a spike, a document or a planning group), Seny prints a summary in the chat, built from the diff and the spec rather than from memory:

```
hero S1–S3 · ready to commit

Stories
S1 · Hero layout — done
- src/components/Hero.astro — new, uses the layout tokens
- Review: APPROVED
S2 · Call to action — done
- src/components/Cta.astro — new; links to #contact
- Decision during the work: the button is a link, not a form (Approach adapted)
- Review: APPROVED after 1 fix round (missing focus style → fixed)
S3 · Hero in Catalan and English — done
- src/i18n/ca.json, en.json — hero strings
- Review: APPROVED · 1 should pending (in chat)

Checks vs baseline: no new failures

What you should review
1. By hand: the hero at 375px and 1440px, light and dark; tab to the button and see the focus ring
2. Look at: Hero.astro:12–40 — the image loading strategy
3. Accepted on purpose: none

Commit: feature: hero section with call to action (hero S1–S3)
[C] Commit   [E] Edit the message   [N] I'll commit it myself
```

"What you should review" only lists what comes from the stories' `Verify` lines, the diff and the review: never generic advice. Documents get a shorter version (what it decides, what changed in your review, what's worth re-reading).

Lost it in the conversation, or after a `/clear`? `/seny:help summary` rebuilds it from disk, before or after the commit.

---

## The documents

### Project documents (`docs/project/`)

| Document | What it holds | Written by | Read by |
|---|---|---|---|
| `product.md` | Vision, users, core needs, MVP, constraints, complexity and planning mode (new apps) | `/seny:research project <idea>` | plan, specs |
| `codebase.md` | The existing code as it is: conventions in practice, test coverage map, tech debt with `file:line`, fragile areas | `/seny:research project` (existing code), `refresh` | plan, evolve, fix |
| `baseline.md` | Which checks already failed, with commands and the commit (an epic branch may keep its own in `docs/epics/<slug>/`) | research (existing code), the last foundation story, implement and fix when it's stale | implement, fix, reviewer |
| `architecture.md` | Stack, structure, data and state, data model, boundaries, conventions, areas **In transition**, key decisions | plan project, research (existing code); updated after your yes | everyone who writes code |
| `design.md` | The one design document: direction, tokens, typography, components, the navigation map, every screen (layout, states, copy), flows, accessibility | plan project (new apps), research (existing UI), `/seny:plan design` | specs, implement, reviewer |
| `mockups/` | Optional HTML mockups, one per screen | plan project, `/seny:plan design` | you, and implement as a reference |
| `roadmap.md` | Epics and evolutions in order, each with a type, size, goal and dependencies (their status is derived from each spec), plus up to three lines of **epic notes** each | plan project, plan, evolve, review | help, and every spec |
| `inputs/` | Reference material kept out of the documents: inventories, briefs, content. No status, never loaded by default | research, plan | whoever follows a link to it |

### Epic documents (`docs/epics/<slug>/`)

| Document | What it holds | Written by |
|---|---|---|
| `spec.md` | Status, size, branch, type, the `Implement:` recommendation; goal, scope, **Codebase** (what exists, for existing code), changes on top of the project docs (architecture, design, dependencies), decisions, open questions, the stories with their statuses and review records, and `Spike findings` | `/seny:plan`, `/seny:evolve`, `/seny:spike`; story statuses by implement and review |

**Who wins when they disagree?** The spec is the source of truth for an epic; `architecture.md` and `design.md` are the source of truth for the app. If the code contradicts them, Seny stops and proposes a change instead of quietly drifting.

**App-wide changes need your yes.** An epic that needs a new shared entity, token, component or screen lists it in its spec ("Changes on top of the project docs") and asks before touching the project docs.

---

## Anatomy of a story

Here is one story from the [example project](../examples/poc-a-poc/docs/epics/streaks/spec.md) as it looked when it was planned, field by field:

```markdown
#### S1 · Count the current streak on scheduled days — `todo`
- Story: As a family member, I want to see how many days in a row I've done a habit, without weekends breaking my weekdays habits, so that streaks feel fair and keep me going.
- Acceptance criteria:
  - [ ] A `daily` habit done today and on the 4 previous days has a streak of 5
  - [ ] A `weekdays` habit counts Monday to Friday only: a weekend without check-ins keeps the streak
  - [ ] Missing the last scheduled day resets the streak to 1 when today is done, 0 when it isn't
  - [ ] Days are counted in the family's time zone, including a daylight-saving change
  - [ ] `GET /habits/:id` returns `currentStreak`
- Approach:
  - `isScheduledDay(schedule, day)` in `packages/shared/src/schedule.ts`, reusing `familyDay.ts:5`
  - `currentStreak(checkIns, today, timeZone)` in `packages/shared/src/streaks.ts`, a pure function
  - Expose it in `apps/api/src/routes/habits.ts:41`, next to `lastCheckIn`
- Files: packages/shared/src/schedule.ts, packages/shared/src/streaks.ts, apps/api/src/routes/habits.ts
- Tests: `tdd` — every criterion, plus a Sunday, a Monday and a daylight-saving day
- Verify: auto — `schedule.test.ts`, `streaks.test.ts`, `habits.route.test.ts` · manual — check in a habit on two days on the simulator and read the API response
- Depends on: —
```

| Field | Why it's there |
|---|---|
| **Id and status** | `S1` = story 1 of this epic (elsewhere: `streaks S1`). The status is the backtick word at the end of the heading; tools read it from there. |
| **Story** | Who wants it and why. Omitted for purely technical stories. |
| **Acceptance criteria** | Outcomes you can check, not tasks. "Has a streak of 5", not "add streak logic". With `tdd`, each one becomes a test. |
| **Approach** | *How* to build it, anchored to real files and symbols. It's what lets the implementer agent start with a clean context without exploring the code again. |
| **Files** | Where the change is expected. Helps keep the story in scope and the reviewer focused. |
| **Tests** | `tdd` for logic, `after` for UI and wiring, `none` for config, styling and docs. Untested code gets characterization tests whatever the mode. |
| **Verify** | *auto*: the tests or commands that prove it (the reviewer checks them). *manual*: what you check by hand before saying "done", on a device if it matters. |
| **Design** | For UI stories: the screen in `design.md` it must match (`../../project/design.md#screen-today`). |
| **Depends on** | Stories that must be built first. A run builds them in order. |
| **Notes** | Appears only if a story stops half-way: what's done, decisions taken, next step. `/seny:implement` resumes from it and deletes it when the story reaches `review`. |

Under the last story of a run, the review loop appends its record:

```markdown
- Review 2026-11-04 (S1): CHANGES REQUESTED
  - [x] [blocker] apps/api/src/routes/habits.ts:58 — streak computed in UTC → pass the family time zone
  - [ ] [should] packages/shared/src/streaks.ts:12 — sort check-ins once, not per call → sort in the caller
```

---

## Story size

Stories used to be small, and a dozen tiny stories meant a dozen reviews. Now a story is a **real chunk of work**, and Seny measures it with three signals:

| | Too small | Right | Too big |
|---|---|---|---|
| Acceptance criteria | 1–2 | 3–8 | more than 8 |
| Areas of the code | — | 1–2 related ones | 3 or more unrelated |
| Approach bullets | 1 | 2–5 | more than 5 |

When a planned story is too small, Seny proposes merging it with a neighbour that touches the same area; when it's too big, splitting it by outcome. You get a quick menu (`[M] merge · [P] split · [K] keep as is`), and nothing changes without your choice. A story that is small on purpose (a risky migration that deserves its own review) stays small.

---

## Statuses and who moves them

| From → to | Who | When |
|---|---|---|
| — → `todo` | `/seny:plan`, `/seny:evolve` | The story is planned |
| `todo` → `in-progress` | `/seny:implement` | Its implementer starts |
| `in-progress` → `review` | `/seny:implement` | The checks pass against the baseline |
| `review` → `in-progress` | the review loop | The reviewer requested changes, or you want a `should` fixed first |
| `review` → `done` | **you**, through the hand-over or `/seny:review done` | The reviewer approved and you checked it by hand |

Epics have a status too, derived from their spec and shown by the state: `todo` (no spec yet) → `in-progress` → `done` (every story done). Nobody edits it by hand. Documents have theirs: `draft` → `approved` (evolution specs pass through `options chosen`).

When the stories of a run become `done`, Seny shows the summary with a message in a [fixed format](configuration.md#commits) and proposes **one commit**: you make it, or say `[C]` and Seny makes it. When the whole epic is done, it also proposes the PR title and body from the spec: one epic, one pull request. Pushing is always yours.

---

## The baseline

**The problem.** Old projects often have failing lint rules, type errors or red tests. If every story had to make everything green, nobody could ever change anything. If nobody looked at the checks, things would rot further.

**The rule.** Before changing code, Seny records which checks already fail. After the change, only **new** failures block. Pre-existing ones are reported, never blamed on you, and fixing one along the way is applauded but not required.

`docs/project/baseline.md` looks like this:

```markdown
# Baseline

Recorded: 2026-11-10 · Commit: `a1b2c3d` · By: codebase analysis

| Check | Command | Result | Pre-existing failures |
|---|---|---|---|
| lint | `pnpm lint` | ✗ 3 errors | src/legacy/cart.js (no-unused-vars ×3) |
| typecheck | `pnpm typecheck` | ✓ | |
| tests | `pnpm test` | ✗ 1 failing of 212 | "checkout applies coupon twice" |
| build | `pnpm build` | ✓ | |
```

After a run, the reviewer compares:

| Check | Baseline | Now | Verdict |
|---|---|---|---|
| lint | 3 errors in `cart.js` | 3 errors in `cart.js` | unchanged, fine |
| tests | 1 failing | 2 failing: the old one and "streak resets at midnight" | **new failure → blocker** |

**When is a baseline stale?** The state snapshot checks it with git every time a command runs:

- **Current**: it was recorded in this branch's history, and every commit since then is yours. Your stories already passed the checks against it, so it's still the right reference.
- **Stale**: it was recorded on another line of history, or **other people's work** came in since (you pulled, merged or rebased onto a teammate's commits). Their red test isn't yours, so before your next run `/seny:implement` or `/seny:fix` runs the checks on a clean tree and records a fresh baseline, telling you what changed.

Where baselines come from: `/seny:research project` records the first one for existing code; for a new app, the last `foundation` story records an all-green one; after that, implement and fix keep it fresh. Never edit it by hand.

---

## Characterization tests

Before changing code that has no tests, Seny first writes tests that pin down **what the code does today**, even if today's behaviour is odd, and runs them green. Then it changes the code. If behaviour moves when it shouldn't, a test goes red.

```ts
// Characterization: documents current behaviour before refactoring formatPrice.
describe('formatPrice (current behaviour)', () => {
  it('rounds half up to 2 decimals', () => {
    expect(formatPrice(10.005)).toBe('10.01 €');
  });
  it('shows negative amounts without a sign (existing quirk, kept on purpose)', () => {
    expect(formatPrice(-5)).toBe('5.00 €');
  });
});
```

Two rules come with them:

- In an evolution, characterization tests must pass **unchanged**. If one needs editing, Seny stops and asks why: either behaviour changed by accident, or the story should say it changes.
- A quirk you want to fix is a separate story (or a `/seny:fix`), not a silent change hidden in a refactor.

---

## Reviews

Every implement run and every fix is judged by **`seny:reviewer`**, a separate agent that:

- has never seen the conversation, so it can't be charmed by your reasoning;
- reads your `CLAUDE.md` rules, the spec, the stories of the run, the project docs and the diff;
- runs the project's checks and compares them with the baseline (it never runs E2E tests; it proposes them);
- can't edit anything: a hook blocks file tools and any command that could change files.

Its checklist, in order: acceptance criteria and the automatic part of `Verify`; scope and architecture (including the rule for new code in areas **In transition**); correctness; tests; types and conventions; design and accessibility (UI only); security.

Each finding has a severity:

| Severity | Meaning | What happens |
|---|---|---|
| `blocker` | Must be fixed before done: an unmet criterion, a bug, a new check failure, a security issue, a broken rule | The run can't be approved |
| `should` | Worth fixing now, but you decide | Listed for you; fixed only if you say so |
| `nit` | Taste | Mentioned in chat, not recorded |

**Automatic or manual.** With the default review mode (`auto`), `/seny:implement` launches the reviewer once every story of the run passes its checks. If there are blockers, the implementer fixes them once (a failing test first when it's a bug) and asks for a **re-review**: a cheaper second look that only verifies the findings and the files the fixes touched. Then it stops and shows you the result. In `manual` mode, implement stops at `review` and you run `/seny:review` yourself. Either way, only you say `done`. How to switch: [configuration](configuration.md#review-mode).

**The learning loop.** If the reviewer finds the same kind of problem in two runs, Seny proposes one new rule for your project's `CLAUDE.md` that would have prevented both. The method gets a little smarter every time it catches something twice.

**What you check.** When the review is approved, Seny shows you the manual part of each story's `Verify` line, merged into one checklist: the things only a human (or a real device) can confirm. Then you decide.

---

## Spikes

Research is forbidden from writing code, and a spec has to decide. Some questions only code can answer:

- Does this BLE library survive reconnection in the background on Android?
- Does Expo cover this native SDK, or do we need bare React Native?
- What does this third-party API *really* return?
- Is this approach fast enough on a cheap phone?

Guessing is rauxa. A **spike** is rauxa with a helmet on:

1. **Frame**: one question, what each answer would change, how we'll know, a time box. You approve.
2. **Try**: throwaway code on a `spike/<slug>` branch. No tests, no polish, never merged. Anything that runs on a device or hardware is run by you, with exact steps; Seny never guesses a result.
3. **Keep or drop**: commit the spike code on its branch for reference, or discard it.
4. **Record**: back on your branch, the findings go into the epic's `spec.md` under `## Spike findings` (or `product.md` when the question is project-wide): answer, evidence, what was tried, consequences for the spec.

Then `/seny:plan <slug>` decides with facts instead of hopes. "We don't know yet, because…" is a valid finding too.

---

## Evolutions and "In transition"

An **evolution** changes *how* the app is built without changing *what* it does: a framework or SDK upgrade, JavaScript to TypeScript, unifying two fetch patterns, swapping a library, restructuring folders.

`/seny:evolve` measures the current footprint, reads the official migration guides for upgrades, and writes its `spec.md` in two runs. The first lays out 2–3 options (including "do nothing for now" when it's real); choosing one sets `Status: options chosen`. The second plans the chosen option as stories:

1. **Characterization tests first** for the areas that will change.
2. **Measurable steps**, each with a `Progress:` line ("migrate the cart module · 3/11 modules"). Every slice leaves the app working.
3. **Final cleanup stories**: remove the old pattern, adapters, flags and dependencies.

Strategies it can choose: **strangler fig** (new beside old, callers move one by one), **expand-contract** (for data and APIs: add the new shape, migrate, remove the old), **adapter**, **feature flag**, **folder by folder** (great for TypeScript or lint migrations), **in place** (only for small, well-tested areas).

While the evolution is open, `architecture.md` carries a row like this:

```markdown
## In transition
| Area | From | To | Rule for new code | Progress | Evolution |
|---|---|---|---|---|---|
| Server state | Redux thunks | TanStack Query | New data fetching uses TanStack Query | 4/11 modules | `state-to-tanstack` |
```

The **rule for new code** is the clever bit: any story, in any epic, that touches server state must use TanStack Query, even before the migration ends. The reviewer treats new code in the old pattern as a blocker. The hole stops getting deeper while you fill it. When the last story is done, Seny checks the old pattern is really gone and proposes removing the row.

---

## Design

UI work has **one design document** for the whole app, `docs/project/design.md`:

- **The system**: direction, semantic tokens mapped to your Tailwind / NativeWind theme, typography, spacing, motion, base components.
- **The navigation map**: how the screens connect (tabs, stacks, the site's pages).
- **Every screen**, as a `screen-<name>` section: purpose and the epic that builds it, layout, components, every state (loading, empty, error, success) with its copy, responsive and platform details.
- **Flows**, including the unhappy path, and **accessibility** rules.

New apps get it during `/seny:plan project`: you pick between two visual directions, then every MVP screen is designed at once, so the app feels like one app and each spec only links to its screens (`Design: ../../project/design.md#screen-today`). Seny can also write **HTML mockups** (`docs/project/mockups/screen-<name>.html`) when you want to see a screen, not just read it. Existing apps get the design that actually exists, described honestly. New screens later? `/seny:plan design <what>`, or the spec proposes them as an app-wide change. If you decline the design, `architecture.md` remembers (`Design: declined on <date>`) and nobody asks again.

Implement uses tokens and base components instead of hard-coded values, and the reviewer checks it, along with semantics, labels, focus, contrast and touch targets. If design skills are installed, `/seny:init` lists them and plan and implement load them ([which ones](configuration.md#design-skills)).

---

## Existing code (brownfield)

Everything above works on old code too, with a few differences:

- **Research maps before anyone plans**: `codebase.md` (conventions in practice, coverage, debt, fragile areas), `baseline.md`, then `architecture.md` and `design.md` *as they are*. `/seny:plan project` writes only the roadmap.
- **Every spec has a `Codebase` section**: what exists where the epic will work, with `file:line`, what is tested and what isn't. A spec without it on existing code fails its self-check.
- **The baseline and characterization tests** keep you responsible only for what you break.
- **Evolutions** change how the app is built, with areas **In transition** that new code must respect.

---

## Shared and private mode

`/seny:init` asks where the documents live:

| | Shared (`docs/`) | Private (`.seny/`) |
|---|---|---|
| For | Your own projects, teams that want the docs in the repo | Client or team repos where you can't add files |
| Committed | Yes, like any code | No: `.seny/` is in `.git/info/exclude` |
| Project rules | `CLAUDE.md` with a `## Seny` section | `.seny/CLAUDE.md`, loaded through a one-line `CLAUDE.local.md` (`@.seny/CLAUDE.md`), also excluded |
| Tracked files modified | Only `CLAUDE.md` (shown to you first) and the new `docs/` | None |

`.git/info/exclude` works like `.gitignore` but lives only on your machine, so nobody else sees a change.

---

## The state snapshot

Every Seny command starts by running `scripts/state.sh`, a read-only script that prints a short picture of the project. It's what lets each command know where you are without reading everything:

```
Docs root: docs
Branch: feature/streaks (default: main)
Uncommitted changes: none
Project rules: CLAUDE.md
package.json: present · lockfiles: pnpm-lock.yaml
Project docs: product.md (approved) architecture.md (approved) design.md (approved) roadmap.md (approved)
Baseline: current (recorded 2026-10-30 at 3f9c2e1, 4 own commits since)
Review mode: auto
Roadmap: 1 done
  2 streaks (epic, M) <- foundation · `in-progress`
  3 family-sharing (epic, M) <- streaks · `todo`
Open epics:
  streaks (M): 1/3 done · 1 in-progress · 1 todo · spec.md (approved)
Done epics (1): foundation
Open stories:
    streaks S2 · Show the streak on the habit card — `in-progress`
    streaks S3 · Remind before the streak breaks — `todo`
```

It shows every document's status and every epic's size, so each command knows what's pending. Finished work collapses into one line, so the snapshot costs the same in month one and in month twenty. It runs from the repository root even if you started Claude Code in a subfolder, and it never fails a command: if something is missing, it just says so.

---

## Context hygiene

Long sessions get expensive and forgetful. Seny's habits:

- **`/clear` between runs.** Each command's last line suggests it. The documents carry the state, so every run starts light.
- **One agent per story.** In an implement run, each story is built by a fresh implementer agent; the main conversation only keeps its report.
- **`Notes:` when a story stops half-way.** If an implementer stops, the run writes what's done and what's next under the story; the next `/seny:implement` resumes from it.
- **Explore subagents** for big sweeps (codebase analysis, evolution footprints): they read a lot and return only conclusions.
- **Approach lines** so implementing doesn't re-explore what planning already found.

---

## Glossary

| Term | Meaning |
|---|---|
| **Seny** | Catalan for level-headed common sense: knowing how much is enough. |
| **Rauxa** | Seny's rival: the sudden, reckless impulse. Welcome in spikes, banned near the database. |
| **Pinya** | The base of a Catalan human tower. Seny's `foundation` epic plays that role. |
| **RPI** | Research → Plan → Implement: understand, decide, build. |
| **Track** | How much process a change gets: Direct, Fix, Spike, Light, Epic, Evolve or Project. |
| **Planning mode** | How many stops a new app's planning makes after `product.md`: seny (4), balanced (2) or rauxa (1). Recommended from the measured complexity. |
| **Rauxa mode** | The one-stop planning mode: architecture, design, roadmap and foundation spec in one run, one interview, one review. |
| **Epic** | One roadmap row: a deliverable capability with its own `spec.md`, branch and pull request, made of a flat list of stories. |
| **Spec** | `spec.md`: everything one epic needs (codebase, decisions, changes to the project docs, stories). The source of truth for the epic. |
| **Size** | S, M or L: how deep an epic's spec goes. Not a story count. |
| **Story** | A complete outcome that works end to end: 3–8 acceptance criteria, one or two related areas. |
| **Implement run** | One `/seny:implement`: one, several or all stories, each by a fresh implementer agent, then one review, one summary, one commit. |
| **Tweak** | A change you ask for after seeing the result. Applied on the spot, with `design.md` and the spec synced; not a reason to re-plan. |
| **Implementer** | `seny:implementer`, the agent that builds one story with a clean context and reports back. Never edits the spec, never commits. |
| **Document status** | `draft` until you approve it, then `approved`; evolution specs pass through `options chosen`. |
| **Vertical slice** | A story that cuts through every layer it needs (UI, logic, data) so it works on its own, instead of "all the database first". |
| **Baseline** | The recorded state of the checks before a change, so that only new failures block. |
| **Characterization test** | A test that pins down what existing code does today, before changing it. |
| **Spike** | A time-boxed experiment with throwaway code to answer one question. |
| **Evolution** | A change to how the app is built, migrated in small working steps. |
| **In transition** | An area of the architecture halfway through an evolution, with a rule for new code. |
| **Strangler fig** | Migration where the new implementation grows beside the old one until the old one can be removed. |
| **Expand-contract** | Migration for data and APIs: add the new shape, move readers and writers, remove the old shape. |
| **Blocker / should / nit** | Review severities: must fix, worth fixing, taste. |
| **Review mode** | `auto` (implement calls the reviewer) or `manual` (you run `/seny:review`). |
| **Epic notes** | Up to three lines per epic in the roadmap: decisions already taken and pointers to detail, so small specs read little. |
| **Inputs** | `docs/project/inputs/`: reference material kept out of the documents and read only on demand. |
| **Commit summary** | What changed, the review and what you should check, printed before every commit and rebuildable with `/seny:help summary`. |
| **Docs root** | Where Seny's documents live: `docs/` (shared) or `.seny/` (private). |

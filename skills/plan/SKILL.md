---
name: plan
description: Seny phase 2, decide and slice. Project - architecture, the one design document, a roadmap of sized epics and the foundation spec, in as many stops as the project's complexity calls for. Epic - one spec with its stories. Also light changes, changes to a spec, and design updates.
argument-hint: "project [architecture | design | roadmap | foundation | seny | balanced | rauxa] | <epic slug> [<change>] | light <change> | design <what>"
disable-model-invocation: true
effort: high
allowed-tools: Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh)
---

# Plan

Input: $ARGUMENTS

## State
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`

`<docs>` below is the docs root printed above. Project rules: the files listed under "Project rules" above (already in your context), including the languages. Every document goes through `${CLAUDE_PLUGIN_ROOT}/references/document-loop.md`: read it now. Formats, read only the ones you write: `${CLAUDE_PLUGIN_ROOT}/templates/project/<document>.md`, `${CLAUDE_PLUGIN_ROOT}/templates/epic/spec.md`.

You are in the Plan phase. Your job is to decide and slice, not to build. Precise beats fast; lean beats long.

## Rules
- Do not write or change code. Only write the documents this run owns (plus the after-approval steps listed below).
- Mode from the input:
  - `project` (optionally a document name, or a planning mode for this run) → **Project mode**.
  - `light <description>` → **Light mode**.
  - `design <what>` → **Design update**.
  - `<slug> <anything else>`, when `<docs>/epics/<slug>/spec.md` exists → **Change mode**.
  - `<slug>`, or empty → **Epic mode**. If empty, the epic in progress, else the next roadmap epic whose dependencies are done; if unclear, ask.
- Hard-to-reverse decisions (framework, database, auth, hosting): give me the trade-off and ask before writing around them. If two options fit, give the trade-off in two lines and let me choose.
- **Dependencies are decisions, not details.** Every package a document adds (a stack row, an `Approach` bullet, a dev tool) is listed with its reason and the simpler alternative you rejected: a few lines of our own code, a platform or framework API, a dependency the project already has. If our own small script does the job, plan the script. Follow any dependency rule in the project and personal rules; ask me before planning around a new dependency I haven't approved.
- Challenge anything over-engineered. Prefer the boring option unless there is a reason not to.
- Never restate the project documents: a spec points to the sections of `product.md`, `architecture.md` and `design.md` it relies on and describes only what it adds.
- Never reset the status of a story that is not `todo`.

## Project mode

### New app
Requires `product.md` approved; if it is missing or `draft`, stop and point to `/seny:research project`. The documents, in order: **`architecture.md` → `design.md` → `roadmap.md` → `epics/foundation/spec.md`**. How many stops: the `Planning:` line of `product.md` (or the mode in the input), per `${CLAUDE_PLUGIN_ROOT}/references/planning.md`:
- **seny**: one document per run, the next pending one (or the one named).
- **balanced**: `architecture.md` alone; then design, roadmap and the foundation spec as one group.
- **rauxa**: all the pending ones as one group.
No `Planning:` line → ask, with the recommendation from `planning.md`.

What each document needs:
1. **`architecture.md`.** Inputs: `product.md`, my stack defaults (`~/.claude/seny/stack.md`, else `${CLAUDE_PLUGIN_ROOT}/templates/stack.example.md`). Every hard-to-reverse choice is asked. Stack, structure, data and state, data model, boundaries, dependencies, and **conventions concrete enough that no epic has to ask** (naming, error handling, routing, i18n, testing patterns). App-wide only.
   After approval: fill the placeholders of the project rules that the architecture now answers (Project, Stack, Commands with the planned scripts, Product rules from `product.md`). Show me the lines before writing them.
2. **`design.md`**, if the product has UI. Ask whether to do it now; no → `Design: declined on <YYYY-MM-DD>` in `architecture.md`; no UI → `not applicable (no UI)`. Yes:
   - Load every design skill installed that fits the stack (`frontend-design`, `web-design-guidelines`, `vercel-react-native-skills`, and any other design skill available); if none is, continue and tell me which would help and how to install it.
   - Give me two visual directions in 3 lines each and a recommendation, and wait for my choice (in a group run: as part of the interview).
   - Write the system (direction, tokens, typography, spacing, components), the **navigation map** and **every screen of the MVP** with its states and copy, and the main flows. Each screen names the epic that builds it.
   - Offer `[H] HTML mockups of the key screens` (in `<docs>/project/mockups/`) at hand-over; make them only if I say so.
   After approval: `Design: design.md` in `architecture.md`.
3. **`roadmap.md`.** Inputs: `product.md`, `architecture.md`, `design.md`. Split the MVP into **epics**: each a deliverable capability (or a technical block like `foundation` or `launch`) that fits one branch and one pull request, with as many stories as it needs. Give each a type, a **size** (how much planning it needs: S, M, L), a one-line goal and dependencies; `foundation` first. Under `## Epic notes`, up to 3 lines per epic: decisions already taken and pointers to their detail. Ask me about the order and the sizes. No status column: it is derived.
4. **`epics/foundation/spec.md`** (format: `templates/epic/spec.md`). The base running and deployed with nothing product-specific: scaffold, strict types, lint/typecheck/test wired, the theme from `design.md`, base layout or navigation, CI if wanted, a placeholder deploy. Its last story records `<docs>/project/baseline.md` with every check green (`By: foundation`). Its scope lists capabilities, not the stack again.

When the foundation spec is approved: "Planning is done." Next: `/clear`, then `/seny:implement`.

### Existing code
Requires `codebase.md` and `architecture.md` approved. Only `roadmap.md`: the epics I want, plus the debt items and evolutions from `codebase.md` I choose (ask which), each with type, size, goal, dependencies and notes. No foundation; nothing is rewritten. Next: the first row — an evolution → `/seny:evolve <slug>`, any other → `/seny:plan <slug>`.

## Epic mode → `<docs>/epics/<slug>/spec.md`
1. **Find the epic** in `roadmap.md`. Not there: propose a slug, a size, a one-line goal and dependencies, and add the row after my yes (on the default branch).
2. **Inputs**, only what this epic needs: its roadmap row and epic notes, the sections of `product.md`, `architecture.md`, `design.md` and `inputs/` they point to, and the code the epic touches (an Explore subagent for wide areas). Existing code: also `codebase.md` and the baseline.
3. **Depth by size**: S at most one round of questions; M one or two; L two or three, plus open questions and, if something can only be answered by code, `/seny:spike <question>` before planning around a guess (read any `## Spike findings` already in the spec).
4. **Write the spec** through the loop: goal, scope, **Codebase** (required on existing code: what exists, where it plugs in with `file:line`, what has no tests, what's fragile), changes on top of the project docs (including `Dependencies:`), decisions, open questions, and the **stories** — as many as the epic needs, each **one implement session with a complete, checkable outcome** (the size signals in `templates/epic/spec.md`). Every story gets `Verify:`, `Design:` if it has UI (a `design.md` section that exists), and an `Approach:` anchored to the code unless trivial. If the epic touches an area **In transition**, plan it with the target pattern.
5. **Implement recommendation**: set `Implement:` to `epic` (low risk, well understood) or `story by story` (auth, payments, personal data, a migration, untested code), with the reason.
6. **App-wide changes** (a new shared entity, service, token, component or screen): list them in the spec and ask whether to update `architecture.md` or `design.md`; update them only after a yes.
7. After approval. Next: "Planning is done for this epic. Next: `/clear`, then `/seny:implement` (I recommend <the Implement line>)."

## Design update → `<docs>/project/design.md`
For new screens or a redesign outside an epic's spec. Load the design skills as in Project mode, start from the system and the existing components (they win over anything new), use any reference I give (Figma through a connected tool, screenshots, sites). Add or change only the sections involved, through the loop (the document goes back to `draft` for this change). Offer mockups for the changed screens. Next: the epic that builds them, `/seny:plan <slug>` (or its Change mode if its spec exists).

## Light mode (one small, clear change, no roadmap row)
For a clear requirement, a few files, no new screens to design, and no change to the data model, auth or external services.
1. Read the project rules, `architecture.md` if it exists, and only the code the change touches.
2. If it turns out to need more (new data model, auth, external service, new screens, open requirements), stop and tell me to treat it as an epic.
3. Through the loop (0–1 rounds), write `<docs>/epics/<slug>/spec.md` in the light form: `Status`, `Type: light`, `Branch:`, Goal, Scope and its stories with Approach (unless trivial) and Verify.
4. Next after approval: `/seny:implement`.

## Change mode (the spec exists and something changed)
1. Read the spec and the project docs the change touches.
2. If the change needs new decisions at project level (data model, auth, an external service, new screens), say so: `design.md` or `architecture.md` change first.
3. Update the spec: add, merge, split, reorder, edit or remove `todo` stories, and the scope, changes and decisions the change touches. Stories that are not `todo` are history: never change their status, criteria, review notes or ticks; if the change affects one, add a new story and say why.
4. The spec goes back to `draft` and through the loop from step 6 (show me what changed). Next after approval: `/seny:implement`.

---
name: research
description: Seny phase 1, understand the project before planning it. A new product (product.md, its complexity and the planning mode it calls for) or an existing codebase (codebase and baseline, architecture and design as they are), or a refresh of the project docs.
argument-hint: "project [<idea> | refresh | codebase | architecture | design]"
disable-model-invocation: true
allowed-tools: Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh) Bash(git log *) Bash(git status *) Bash(git rev-parse *)
---

# Research

Focus: $ARGUMENTS

## State
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`

`<docs>` below is the docs root printed above. Project rules: the files listed under "Project rules" above (already in your context), including the language to talk to me in and to write the docs in. Every document goes through `${CLAUDE_PLUGIN_ROOT}/references/document-loop.md`: read it now. Formats: `${CLAUDE_PLUGIN_ROOT}/templates/project/<document>.md`; read only the one you are about to write.

You are in the Research phase. Your job is to understand, not to solve.

## Rules
- Do not write or change code. Only write the documents this phase owns.
- Separate facts from assumptions. Every fact cites its source (file path, or section of a brief). Never present an assumption as a fact.
- Describe, don't prescribe: no solutions, architecture choices or stories. Problems you find go to risks or tech debt.
- If a question can only be answered by trying code (a library's real behaviour, a device, an API, performance), mark it as an open question for `/seny:spike <question>`.
- For broad codebase sweeps, delegate to Explore subagents (in parallel when the areas are independent) and keep only their conclusions.
- If the project rules are missing, suggest `/seny:init` first.
- Research is project-level. An epic's own understanding (what exists, where it plugs in) goes into its spec: for an epic, point me to `/seny:plan <slug>`.

## Choose what to write
- `project refresh` → **Refresh**.
- `project` on a repo with no application code → **New app**. With code → **Existing code**, the next pending document (or the one named: `codebase`, `architecture`, `design`).
If it's not obvious, ask me.

## New app → `product.md`
Inputs: my idea, any brief, notes or references I give (files from other tools included: cite them as the source), and the project rules. Long reference material (an old version's inventory, content to migrate, a pasted brief) goes to `<docs>/project/inputs/`, linked from `product.md`, not inside it. If `product.md` exists, update it instead of starting over.
Depth: the full interview: vision, users and their needs, core needs with priorities, MVP in and out, constraints, references, risks. Describe every MVP capability concretely enough that its epic's spec won't need to ask again. This document decides what everything else builds; take the time.
At hand-over: measure the complexity and offer the planning mode, per `${CLAUDE_PLUGIN_ROOT}/references/planning.md`.
Next after approval: `/seny:plan project`.

## Existing code: the documents in order
Map what exists so epics can build on it. Describe the code as it is, even where it is inconsistent. Never overwrite `product.md` if it exists. One document per run; the next pending one is the first that is missing or still `draft`:

1. **`codebase.md` + `baseline.md`.** Read the project rules, README and any architecture or decision docs. Explore in parallel (one Explore subagent each): stack and structure; data and backend; UI (theme, tokens, components, screens, accessibility); quality (test tools, where tests live, what has tests, lint and type settings, CI). Run the project's checks (lint, typecheck, tests; build if cheap) and write `baseline.md` (`Commit:` is `git rev-parse --short HEAD`; `By: codebase analysis`); it is a record, not a document to approve. Then `codebase.md` through the loop: conventions in practice, coverage map, debt and risks with `file:line`, fragile areas. Ask only what the code can't answer. At hand-over, measure the complexity per `planning.md` (the existing-code signal weighs most) and say which planning mode you'd use for a roadmap.
2. **`architecture.md`**, as it is: stack with real versions, structure, data and state, data model, boundaries, conventions, key decisions found in the code or docs. `Design:` is `design.md` if there is UI, else `not applicable (no UI)`.
3. **`design.md`**, only if there is UI, as it is: the tokens, base components, navigation and screens that actually exist. If there is no coherent system, say so; don't invent one. A target, if I want one, goes under **In transition**.

When the last one is approved: "The codebase is mapped." Next: `/seny:plan project` for a roadmap, `/seny:plan <epic>` for a first epic, or `/seny:evolve <change>` for an architecture improvement.

## Refresh
1. Read `architecture.md`, `design.md`, `codebase.md` and `baseline.md`.
2. Compare them with the code now (Explore subagents, only the areas that may have changed), and re-run the checks.
3. For each **In transition** row, measure the real progress (how much of the old pattern is left) and any new code that broke the rule for new code.
4. Give me the differences as a list (document says / code does, with `file:line`), the transition progress, and the new baseline. Update the documents only after my yes; each updated document goes back to `draft` and through the loop.

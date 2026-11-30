---
name: init
description: Set up Seny in a project, new or existing. Detects the stack, commands and repo conventions, asks where the docs live, and creates the project CLAUDE.md and docs folders without overwriting anything.
argument-hint: "[notes about the project]"
disable-model-invocation: true
allowed-tools: Bash(bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh) Bash(git log *) Bash(git branch -a) Bash(git branch --show-current) Bash(git status *) Bash(git ls-files *) Bash(git check-ignore *) Bash(ls *)
---

# Seny init

Notes: $ARGUMENTS

## State
!`bash ${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`

## Rules
- Never overwrite or rewrite existing content. Existing instructions win: you add to them, and you show me the exact text before writing it.
- Never migrate anything here (package manager, tooling, folders). If something should change, note it as a candidate epic.
- Ask all your questions in one batch, with the question form (`AskUserQuestion`) where the answers are a few known options, your recommendation first; plain numbered questions if that tool isn't available.

## Steps
1. **Detect**, read-only:
   - Instructions already there: `CLAUDE.md` (root and nested), `AGENTS.md`, `.claude/`, `README.md`, `CONTRIBUTING.md`, architecture decision records (`docs/adr/`, `docs/decisions/`).
   - Stack and commands: `package.json` (all of them in a monorepo: `pnpm-workspace.yaml`, `turbo.json`, `apps/*`, `packages/*`), scripts for dev, lint, typecheck, test, e2e, build; the lockfile.
   - Repo conventions: commit style from `git log --oneline -30` (a convention only if most commits follow one pattern), branch naming from `git branch -a`, `.github/pull_request_template.md`, `.github/workflows/`.
   - New project or existing one: application code or not.
   - Languages my personal rules already state (to talk to me, and for what is written to the repo).
   - Design skills installed (`frontend-design`, `web-design-guidelines`, `vercel-react-native-skills`, others), for apps with UI.
2. **Ask**, in one batch:
   - **Languages**: the one Seny talks to me in (questions, summaries, menus), and the one for the repo (Seny documents, code comments, commit messages). Defaults from my personal rules if they state them; then I only confirm. The words the tools read (`Status:`, `Size:`, story headings, section titles) stay in English whatever the language.
   - Where Seny's docs live:
     - **Shared** — `docs/` in the repo, committed (your own projects, teams that want them).
     - **Private** — `.seny/`, kept out of git with `.git/info/exclude` (client or team repos where you can't add files). Nothing tracked is modified.
   - Package manager, only if the lockfile doesn't match the one preferred in my personal rules (`~/.claude/CLAUDE.md`): keep the project's one for this repo (recommended in someone else's repo), or plan a migration later.
   - Confirm what you detected: stack, commands, commit and branch conventions. The repo's conventions override my personal ones.
   - In a monorepo whose packages have different stacks: whether to add a `CLAUDE.md` per package.
   - Commits: the convention you detected (with 2 real examples), or, if there is none, Seny's format (`${CLAUDE_PLUGIN_ROOT}/references/commits.md`: `feature: show streak badge on habit card (streaks S3)`). Whatever I confirm is written under Repo conventions → Commits and used for every commit.
   - Review mode: `auto` (recommended: each `/seny:implement` run ends with the independent reviewer, which fixes blockers once; you still decide `done`) or `manual` (you run `/seny:review`).
   - **Design skills**, only for an app with UI: which ones you found, which would help for this stack and are missing, each with its install command. I decide; installing them is mine.
3. **Write**, after my answers:
   - **Shared mode**:
     - No `CLAUDE.md` → create it from `${CLAUDE_PLUGIN_ROOT}/templates/CLAUDE.project.md`, filled in with what you detected. Leave `<placeholders>` only for what you couldn't detect (Project description, Product rules).
     - Existing `CLAUDE.md` → append the template's `## Seny` section, plus any detected command or convention it doesn't already state. Show me the section before appending.
     - Create `docs/project/` and `docs/epics/` with a `.gitkeep` each.
   - **Private mode**:
     - Create `.seny/project/` and `.seny/epics/`.
     - Write the filled template to `.seny/CLAUDE.md`.
     - Make Claude Code load it in every session: add the line `@.seny/CLAUDE.md` to `CLAUDE.local.md` at the repo root (create it if missing; if it exists, show me the line before appending).
     - Append `.seny/` and `CLAUDE.local.md` to `.git/info/exclude`. Nothing tracked changes.
   - Either way, the file with the Seny rules gets the lines `- Seny docs: \`<docs root>\``, `- Seny review: <auto | manual>` and `- Seny language: chat <code> · repo <code>`.
   - Monorepo, if I said yes: a short `CLAUDE.md` per package with its stack and commands (shared mode only).
4. **Permissions**: propose the detected check commands for `.claude/settings.local.json` → `permissions.allow`, so lint, typecheck, tests and build run without a prompt, e.g. `Bash(pnpm lint)`, `Bash(pnpm typecheck)`, `Bash(pnpm test)`, `Bash(pnpm test *)`, `Bash(pnpm build)`. Only checks: never dev servers, deploy, release, e2e or install scripts. Merge with the existing file, never replace it, and show me the result before writing. Then check it is ignored by git (`git check-ignore .claude/settings.local.json`); if not, append it to `.git/info/exclude`.
5. **Personal defaults**: if `~/.claude/CLAUDE.md` doesn't exist, offer to copy `${CLAUDE_PLUGIN_ROOT}/templates/CLAUDE.personal.example.md` there as a starting point I'll edit. If `~/.claude/seny/stack.md` doesn't exist, offer the same with `${CLAUDE_PLUGIN_ROOT}/templates/stack.example.md` (stack choices for new apps, read only by `/seny:plan project`). Never touch files that exist.
6. **Stop.** Tell me what you created (paths), what you couldn't detect, and the next step:
   - Existing code → `/seny:research project` (analyses the codebase, records the checks baseline).
   - New project → `/seny:research project <the app idea>`. Fill only what you detected in the project rules: Stack, Commands and Product rules stay as placeholders until `/seny:plan project` approves the architecture and fills them.

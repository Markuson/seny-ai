# FAQ and troubleshooting

Questions people ask, and what to do when something surprises you. Can't find yours? `/seny:help <your question>` often knows.

- [Using Seny](#using-seny)
- [Working with stories](#working-with-stories)
- [Reviews](#reviews)
- [Troubleshooting](#troubleshooting)

---

## Using Seny

**How many times does planning stop?**
As many as the project deserves. After `product.md`, Seny measures its complexity and recommends a [planning mode](concepts.md#planning-modes): **seny** (4 stops, each document on its own), **balanced** (2: the architecture alone, then the rest) or **rauxa** (1). You choose, and can switch any time with `/seny:plan project <mode>`. After that, every epic is one run: its `spec.md`.

**My documents are getting long.**
Long isn't wrong: some products need the detail. Each document has a typical size, and when a draft is clearly longer Seny says why and offers to keep it, move raw material (inventories, pasted content, long comparisons) to `docs/project/inputs/`, or trim specific parts. You choose; it never cuts decisions on its own.

**Can I make it go faster?**
Yes. Plan a new app in **rauxa** mode (`/seny:plan project rauxa`): everything after the product in one run. Implement a whole epic in one run (`/seny:implement epic`): one review, one commit. Say "go ahead" during an interview and Seny stops asking and writes with its recommended answers. Size epics honestly: an S spec gets at most one round of questions. And changes outside the roadmap can use `/seny:plan light`.

**What's the difference between an epic, a light change and a fix?**
An **epic** is a roadmap row: a capability users (or the project) need, with its own branch and PR. A **light change** is a small, clear improvement that doesn't deserve a roadmap row (a story or two). A **fix** repairs something that should already work. `/seny:help <what you want>` picks for you.

**Should an epic have sub-epics?**
No. Seny has three levels: project, epics, stories. If an epic's stories need grouping, split it into two epics on the roadmap.

**I lost the summary of what was done. Can I see it again?**
Yes: `/seny:help summary`. It rebuilds it from git and the spec, before or after the commit, even after `/clear`, and offers the recent ones to pick from.

**Do I have to use every command?**
No. Most days you'll use two: `/seny:plan <slug>` and `/seny:implement`. Bugs go to `/seny:fix`, tiny things don't need Seny at all (the Direct track), and `/seny:help` tells you which track a change deserves.

**My project already has a `docs/` folder. Will Seny make a mess?**
No. Seny only uses `docs/project/` and `docs/epics/` and ignores everything else in `docs/`. If you prefer another place, change the line in your project rules to, say, `- Seny docs: \`documentation/seny\``, and move the folders there.

**I already have a brief, a PRD or brainstorming notes from another tool.**
Pass the file: `/seny:research project path/to/brief.md` for a new app, or `/seny:plan <slug> path/to/notes.md` for one epic. Seny reads it, cites it as the source, and writes Seny's own documents. Keep the original as read-only input: from then on, the Seny documents are the source of truth.

**Does it work without tests, or without a `package.json`?**
Yes. Checks are optional: with none defined, the baseline is skipped and stories are verified through their `Verify` lines and the review. When you add checks later, the next run records a baseline. The best moment to add them is `foundation` (new apps) or an early evolution (old ones).

**Is it only for JavaScript?**
The method isn't: commands come from your project rules, and conventions from your `CLAUDE.md` files. Some templates mention Tailwind or NativeWind as examples; ignore what doesn't apply. The author's defaults are TypeScript-flavoured because that's what he builds.

**Can a team use it?**
Yes, in shared mode. The documents are Markdown in the repo, reviewed in PRs like code. Practical tips: one person per epic, commit `spec.md` with the code of each run, and resolve spec conflicts like any merge conflict (statuses are one word at the end of a line, so conflicts are small). The baseline notices teammates' work and refreshes itself.

**How big should a story be?**
A complete outcome worth reviewing on its own: 3 to 8 acceptance criteria, one or two related areas of the code, 2 to 5 approach bullets. Seny proposes merging stories smaller than that and splitting bigger ones ([story size](concepts.md#story-size)). If it has no user-visible or testable outcome, it's probably a task inside another story.

**When should I `/clear`?**
Between runs (after a document, after a spec, after an implement run), whenever a command's last line suggests it, and whenever the session feels slow or forgetful. Nothing is lost: the state lives in the documents.

**Can I use Seny in a repo I don't own?**
Yes: private mode keeps everything in `.seny/`, invisible to git. See [configuration](configuration.md#private-mode).

---

## Working with stories

**How do I abandon or postpone a story?**
Use Change mode: `/seny:plan <slug> drop S3, it's not needed anymore` or `… move S3 to a separate epic`. Stories that already started stay in the spec as history; Seny adds a note or a follow-up story instead of rewriting them. Revert any half-done code yourself with git.

**The spec turned out wrong in the middle of a run.**
That's exactly when the implementer stops instead of improvising. Run `/seny:plan <slug> <what changed>`, then `/seny:implement` again. If the change is app-wide (new data model, new screens), the spec proposes it for `architecture.md` or `design.md` first.

**Can I work on two epics at the same time?**
Yes, one after the other: each epic has its own branch, so commit (or stash) before switching, and each review sees one run. With several epics in progress, `/seny:help` lists them and asks which one to continue. Running epics in parallel sessions isn't part of Seny any more: two things at once meant twice as much to review.

**A story stopped half-way.**
Each story runs in its own implementer agent, so context rarely runs out. When an implementer stops (a question only you can answer, a check it can't fix), the run writes `Notes:` under the story (done so far, decisions, next step). Run `/seny:implement` again: it resumes from the notes. If a session ended abruptly before the notes were written, the story is still `in-progress`; implement will read the diff and carry on.

**I don't like a detail now that I see it. Do I have to re-plan?**
No. Say what you want ("center the headlines as a block"): it's a [tweak](concepts.md#tweaks). Seny applies it, runs the checks, and updates `design.md` and the spec to match, so the docs never drift. Only a real change of scope (new behaviour, data, screens, dependencies) goes through `/seny:plan`, and Seny tells you why in one line.

**I want to change a story's acceptance criteria.**
If it's still `todo`: `/seny:plan <slug> <change>`, or edit `spec.md` by hand, it's your file. If it's already started, prefer a new story for the extra work, so the review of the current one stays meaningful.

**Can I edit the documents by hand?**
Yes, they're yours. Keep the shapes the tools read: story headings like `#### S2 · Title — \`status\``, the `Status:` line at the top of each document, roadmap rows starting with `| <number> |`, and the `Recorded: … · Commit: \`sha\`` line of the baseline (never edit the baseline by hand, though; re-record it).

**Where's the commit? Seny didn't commit.**
Commits are yours. Seny proposes one per run and makes it only after your `[C]` (or automatically, if you told it to for the session). Answering `[N]` leaves it to you; `/seny:help summary` shows the summary again.

**Why do commit messages look the same every time?**
On purpose: one fixed format, `<type>: <description> (<epic> <stories>)`, with the type chosen by rule. See [commits](configuration.md#commits). If your repo has its own convention, `/seny:init` records it and that one wins. See [configuration](configuration.md#commits).

---

## Reviews

**The reviewer flagged something I disagree with.**
You're the boss. A `should` is optional by definition. For a `blocker`, explain why it's fine, and tell Claude to mark the stories `done` anyway: only you move stories to done, and that works both ways. If the reviewer keeps flagging something you accept, add a line to your project rules ("we allow X because Y"): it reads them on every review.

**I changed the code by hand after the review.**
Run `/seny:review` for a fresh review of the current diff.

**The work is already committed. Can it still be reviewed?**
Yes: `/seny:review <ids> main..HEAD` (or any git range).

**Why doesn't the reviewer just fix the problems it finds?**
Because then nobody would review the fixes. The reviewer judges, the implementer fixes, and the reviewer looks again. In `auto` mode this all happens inside `/seny:implement`, so you don't pay for the separation with extra commands.

**Can I skip the review?**
For one run: `/seny:implement epic no-review`. For a whole project: `- Seny review: manual`, then review when you want with `/seny:review`. For tiny things, use the Direct track instead.

---

## Troubleshooting

**"Seny guard: git push is blocked"**
Working as intended: Seny never pushes. Push the branch yourself. If you really want Claude to push in a session, start Claude Code with `SENY_ALLOW_PUSH=1 claude`.

**The checks ask for permission every time.**
Allow your check commands once, per project (`.claude/settings.local.json`, which `/seny:init` offers to set up) or for every project (`~/.claude/settings.json`). See [permissions](configuration.md#permissions). If another hook of yours rewrites commands, allow the rewritten form too.

**`/seny:…` commands don't appear.**
Check the plugin is installed and enabled in `/plugin`, then restart Claude Code. With a local clone, make sure the marketplace points to the folder that contains `.claude-plugin/`.

**The hook doesn't seem to do anything.**
Restart Claude Code after installing or updating the plugin: hooks load at startup.

**The snapshot shows the wrong docs root.**
The `Seny docs:` line must look exactly like `- Seny docs: \`docs\`` in `CLAUDE.md`, `CLAUDE.local.md` or `.seny/CLAUDE.md`. Without it, Seny uses `.seny/` if it exists, else `docs/`.

**My roadmap has no Status column any more.**
Since 0.8 the state derives each epic's status from its spec, so branches never conflict over the roadmap. Old roadmaps with a Status column still work; the column is simply ignored.

**The baseline is always "stale".**
Seny considers a baseline stale when commits by *other people* arrived after it. If you commit with different emails (work and personal, or one per machine), your own commits look like someone else's. Use the same `git config user.email` on every machine, or simply let implement re-record it: it costs one pass of the checks.

**The reviewer was blocked from running a command.**
Its hook blocks anything that could write files, including redirections like `> file`. `2>&1`, pipes into `tail` or `grep`, and `> /dev/null` are fine. If a project check genuinely writes files (coverage reports, build output), that's allowed: the block is about the command shape, not the check. If a legitimate read-only command is blocked, please open an issue with the command.

**A story doesn't appear in the snapshot.**
Its heading probably lost its shape. It must be `#### S<n> · <title> — \`<status>\``, with the status as the last thing on the line.

**How do I know a change to Seny itself didn't break something?**
`bash tests/run.sh` runs the guard and snapshot tests and lints the repo (manifests, paths, links, retired wording). CI runs it on Linux and macOS.

**I work on macOS and Linux.**
Both are supported: the scripts use only bash 3.2 and the BSD/GNU-compatible subset of `grep`, `sed` and `awk`.

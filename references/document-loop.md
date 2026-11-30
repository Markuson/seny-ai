# Document loop

Shared by `/seny:research`, `/seny:plan` and `/seny:evolve`. A run writes **one document** (or, for a whole project in balanced or rauxa mode, a group: see `${CLAUDE_PLUGIN_ROOT}/references/planning.md`), gets it approved, commits, and stops. The next run starts fresh (`/clear`) and reads the approved documents from disk.

Planning is proportional: how hard you interview me depends on what the document decides.

**Languages.** Talk to me (questions, menus, summaries) in the chat language of `Seny language:` in the project rules, and write documents in its repo language. Without that line: my personal rules, else English for both. The words the tools read stay in English: `Status:`, `Size:`, `Branch:`, `Type:`, `Implement:`, `Planning:`, story headings and statuses, section titles.

**Quick answers.** At decision points (start of a run, hand-over, commit) offer short lettered or numbered choices, e.g. `[A] Approve`, and accept the letter, the word, or my own words. The interview itself uses the question form described in step 3, not letters.

## Depth by weight

| Document | Question rounds |
|---|---|
| `product.md` (new app) | as many as it takes, usually 2–4 |
| `architecture.md` (new app) | as many as it takes, usually 2–3 |
| `design.md` (new app) | 1–2, plus my choice between two visual directions |
| `roadmap.md` | 1–2 |
| `spec.md`, size L | 2–3 |
| `spec.md`, size M (and `foundation`) | 1–2 |
| `spec.md`, size S, or a light spec | 0–1 |
| Existing code: `codebase.md`, `architecture.md`, `design.md` as they are | 1: only what the code can't answer |
| Evolution `spec.md`, options part | 1, then my choice between options |

## Steps

0. **Announce.** One short block before anything else: the document (or the group) you'll write, what you'll read, and the depth (rounds of questions). For a group, follow `planning.md` instead of the steps below.
1. **Inputs.** Read the documents this one builds on (the caller lists them), and only the parts you need: an epic reads its roadmap row and its **epic notes** first, then the sections of `product.md`, `architecture.md` or `<docs>/project/inputs/` they point to. If an input is still `Status: draft`, stop: tell me to review and approve it first, unless I say to go on anyway. If this document already exists as a draft with an `## Answers so far` section, an interview was interrupted: resume from it instead of asking again.
2. **Branch.** Project documents are written on the current branch (normally the default one). Epic documents belong on the epic's branch: if I'm on the default branch, propose the branch (`Branch:` of the spec, else `feature/<slug>` or the repo's convention), and create it after my yes, before writing.
3. **Interview.** Ask in rounds of at most 5 questions, grouped by topic.
   - Each question says why it matters for this document and gives your recommended answer. When the answers are a few known options, ask with the `AskUserQuestion` tool (your recommendation first, marked as recommended) so I can answer with a click; I can always write my own. If that tool isn't available, number the questions and options in plain text.
   - After each round, save my answers in the document file itself: `Status: draft` and a temporary `## Answers so far` section. A session that dies mid-interview loses nothing.
   - Don't ask what the inputs or the code already answer. Don't ask what only a later document needs: note it where that document will find it (an epic's detail goes to its **epic notes** in `roadmap.md`, or to a list in your hand-over if there is no roadmap yet).
   - Stop when the remaining unknowns wouldn't change this document, or when I say to go ahead. If something is still unknown after the rounds the table allows, it becomes an open question in the document.
4. **Draft.** Write the document from its template with `Status: draft`, replacing `## Answers so far`. Only this document; nothing else in `<docs>` changes.
5. **Self-check** before showing it to me, with the checklist below (fix what fails) and the size guide (which only produces a note for the hand-over).
6. **Hand over.** The path, a 3–5 line summary, the 2–3 points you're least sure about, the open questions, and the size note if there is one. Then the menu:
   ```
   [A] Approve   [C] Changes (or just write them)   [Q] Ask me more questions
   ```
   Plus the menus the document adds: the planning mode at the hand-over of `product.md` or `codebase.md` (`planning.md`), the story-size fixes of a spec (below).
7. **Changes.** Apply what I ask, and what follows from it in the same document. The status stays `draft`. Tell me what changed, then step 6 again.
8. **Approved.** Set `Status: approved (YYYY-MM-DD)` (evolution options: `options chosen (YYYY-MM-DD)`). Run the after-approval step the caller lists, if any. Then the commit summary, document form (`${CLAUDE_PLUGIN_ROOT}/references/commit-summary.md`; message per `${CLAUDE_PLUGIN_ROOT}/references/commits.md`), with its `[C] [E] [N]` menu. Never push.
9. **Next.** Tell me the next command and suggest `/clear` before it. If this was the last document before implementation, say so plainly: "Planning is done. Next: `/clear`, then `/seny:implement`."

An approved document that changes later (Change mode, a refresh) goes back to `draft` and through steps 6–8 again.

## Size guide

Documents are read again and again by later runs, so every line costs tokens many times. But a document that leaves out a decision costs more: the length has to fit the content, not a number. These are typical sizes, a guide and never a limit:

| Document | Typical size |
|---|---|
| `product.md` | ~120 lines |
| `architecture.md` | ~150 lines |
| `codebase.md` | ~120 lines |
| `roadmap.md` | one row per epic, plus up to 3 lines of notes per epic |
| `design.md` | ~40 lines per screen, plus ~80 for the system |
| `spec.md` | ~50 lines above the stories, ~15 per story |

- **Never cut on your own to fit the guide**, and never drop a decision, a constraint or an acceptance criterion for size.
- **Raw material is the exception, and still my call**: inventories, content dumps, long comparisons, transcripts of what an old system does, pasted briefs. If the draft carries them, propose moving them to `<docs>/project/inputs/<name>.md` (no status, never loaded by default), linked from the line that needs them.
- **Clearly longer than typical** → at hand-over, say so in one line with the reason ("210 lines: 14 screens and three user roles"), and give me the choice: keep it as it is (your recommendation when the detail is needed), move specific sections to `inputs/`, or trim specific parts (name them). Change nothing until I choose.
- **Clearly shorter than typical** is fine when the self-check passes. If it's short because things are still unknown, say which, and whether another round of questions would fill them.

## Self-check per document

- **product.md**: every core need has a priority; the MVP's in and out are explicit; assumptions are marked; no technology or solutions; the Complexity section is filled.
- **codebase.md**: every debt item and fragile area has `file:line`; the coverage map covers the main areas; describes, never prescribes.
- **architecture.md**: every stack row and every listed dependency has a why and a rejected alternative; hard-to-reverse decisions are recorded with the rejected alternative; the data model has exact enum and status strings; boundaries say where auth and validation happen; conventions are concrete enough for every epic to follow without asking; the `Design:` line is set.
- **design.md**: every token has light, dark and a use; text pairs pass AA contrast; base components list their states; the navigation map lists every screen in `product.md`'s MVP; every screen has every state with its copy and names its epic.
- **roadmap.md**: every row has a type, a size, a one-line goal and dependencies that exist, with no cycles; every epic with decisions already taken has its notes; `foundation` comes first in a new app; together the rows cover the MVP in `product.md`.
- **spec.md**:
  - Each story has observable criteria, a `Tests` mode, a `Verify` line (auto and manual), valid `Depends on` ids and an `Approach` unless trivial; UI stories point to a `design.md` section that exists.
  - **Story size** with the signals in `templates/epic/spec.md`: stories too small to stand alone, or too big for one session, are listed at hand-over with a proposal: `[M] Merge S2 and S3 into "<title>"` / `[P] Split S4 into "<a>" and "<b>"` / `[K] Keep them as they are`. Change nothing until I choose.
  - Scope Out is explicit; nothing contradicts or restates `architecture.md` or `design.md`; existing code has its **Codebase** section with `file:line`.
  - Every package an `Approach` installs is in `Dependencies:` with its why and the rejected simpler alternative (own script, platform API, existing dependency), and none is there just for convenience.
  - `Implement:` recommends `epic` or `story by story` from the risk, with a reason.
  - The first story is a thin vertical slice.

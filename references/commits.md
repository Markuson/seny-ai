# Commits

The one source for every commit Seny proposes. Same input, same message, every time.

## When
One commit per run: one per `/seny:implement` (whatever number of stories it built), one per fix, one per approved document or group of documents. Seny commits only after my `[C]` in the commit summary (`references/commit-summary.md`), or automatically when I said so for this session. Never on its own initiative, never a push.

## Which format
1. The repo's own convention, if the project rules record one under **Repo conventions → Commits** (detected by `/seny:init` from the history). Apply the type rules below inside it.
2. Otherwise, the Seny format below.

My personal rules decide *when* to commit, not the format.

## Seny format
```
<type>: <description> (<epic> <stories>)

- S1 <what it delivered>
- S2 <what it delivered>
```
- **Suffix**: the epic and the stories of the run: `(streaks S3)`, `(hero S1–S3)` for a range, `(about S1, S3)` otherwise; `(<slug>)` for a light spec; `(<epic> <S#>)` of the story it touches for a tweak after the commit; nothing for fixes, documents and spikes.
- **Description**: for several stories, the outcome they add up to (`hero section with CTAs and social links`).
- **Description**: in the repo language of `Seny language:` (English without that line), imperative, lowercase start, no final period, at most 60 characters. What the user or the project gains, not how: `show streak badge on habit card`, not `add StreakBadge component and slot`.
- **Body**: one line per story when the run built more than one (`- S2 Download CV and View projects buttons, with analytics events`); for one story, optional, up to 5 lines of key changes. Tweaks made before the commit add one line: `- Tweaks: centred hero headlines, larger CTA gap`. Never a copy of the spec.
- Trailers (co-author lines and similar) as Claude Code or the user's settings add them.

## Type, by rule
| What is committed | Type |
|---|---|
| A story with new behaviour | `feature` |
| A story of an evolution (`Type: evolution`) | `refactor` |
| A story with only configuration or tooling (`Tests: none`, no behaviour) | `chore` |
| A story with only tests (characterization) | `test` |
| `/seny:fix` | `fix` |
| A tweak after its run was committed (`references/tweaks.md`) | `fix` |
| Seny documents, one or a planning group | `docs` |
| Spike code, on its spike branch, never merged | `chore` |

If a story fits two rows, the first one wins. A run with several stories takes the type of the highest row any of them reaches.

## Documents
- One document: `docs: <approve | update> <document> for <project or epic>` → `docs: approve architecture for marcuson.dev`, `docs: approve hero spec`, `docs: update streaks spec`.
- A group (balanced or rauxa planning): `docs: plan <project> (<documents, comma-separated>)` → `docs: plan marcuson.dev (design, roadmap, foundation spec)`.
- Spike findings: `docs: record spike findings for <epic>`.

## Examples
- `feature: show streak badge on habit card (streaks S3)`
- `feature: hero section with CTAs and social links (hero S1–S3)`
- `refactor: move cart data fetching to tanstack query (state-to-tanstack S4)`
- `chore: wire lint, typecheck and format scripts (foundation S2)`
- `test: pin current price formatting (checkout S1)`
- `fix: count streaks in the family time zone`
- `fix: center hero headlines as a block (hero S1)`
- `chore: spike background ble reconnection on android`

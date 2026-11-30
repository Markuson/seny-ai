# Planning modes

How many stops the planning of a whole project makes, chosen from its complexity. Read by `/seny:research project` (to recommend) and `/seny:plan project` (to follow the choice).

## Measure the complexity
At the hand-over of `product.md` (new app) or `codebase.md` (existing code), score these signals in a few words each and fill the **Complexity** section of `product.md` (for existing code, the hand-over only):

| Signal | Low | High |
|---|---|---|
| Users and roles | one kind of user | several roles with different permissions |
| Platforms | one | web and mobile, or iOS and Android with differences |
| Data | content, few entities | many entities and relations, migrations |
| Risk | none | auth, payments, personal data, minors, offline sync |
| Integrations | none | several APIs, devices, BLE, hardware |
| Hard-to-reverse decisions still open | none | framework, database, hosting undecided |
| Open questions | 0–2 | many |
| Existing code (brownfield) | small, tested | large, coupled, little coverage |

Level: **low** when nearly everything is low; **high** when risk is high or several signals are; **medium** otherwise.

## The three modes

| Mode | Stops after product | Recommended for |
|---|---|---|
| **Seny** `[S]` | 4: architecture · design · roadmap · foundation spec, each reviewed on its own | high |
| **Balanced** `[C]` | 2: architecture alone · then design, roadmap and foundation spec together | medium |
| **Rauxa** `[R]` | 1: architecture, design, roadmap and foundation spec together | low |

Offer it at the hand-over, with the reason in one line and the recommendation marked:
```
Complexity: medium — 1 role, web only, a CMS and 3 locales, no auth or payments; 2 open questions.
[S] Seny: one document at a time (4 more stops)
[C] Balanced: architecture alone, then the rest together (2 more stops)   ← recommended
[R] Rauxa: everything else in one run (1 more stop)
```
Record my choice as `Planning: <seny | balanced | rauxa> (chosen YYYY-MM-DD)` in `product.md`. I can change it later; `/seny:plan project seny|balanced|rauxa` overrides it for one run. Existing code without `product.md`: ask the mode when `/seny:plan project` starts.

## A grouped run (balanced or rauxa)
1. **Announce** the documents, in order, and what each one reads.
2. **One interview** for all of them, rounds grouped by document. Hard-to-reverse decisions (framework, database, auth, hosting, new dependencies) are always asked, never assumed. Save answers in the first document's draft (`## Answers so far`).
3. **Write the documents in order**, each from its template with `Status: draft` and its own self-check, each reading the drafts before it.
4. **Brake**: if writing one raises a question that changes it or a later one, stop there, ask, and go on. Never invent an answer to keep going.
5. **One hand-over**: per document, its path, a 3-line summary, the points you're least sure about, the size note if any; then the document loop's menu, where `[A]` approves all of them.
6. **Changes**: I can approve all or one by one. If I change a document others build on, update those too (they stay `draft` until I approve them again).
7. **Approved**: set every status, run each after-approval step, then one commit summary (document form, one block per document) for one commit.

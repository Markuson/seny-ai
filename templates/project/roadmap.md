# roadmap.md

Format for `<docs>/project/roadmap.md` (`<docs>` is the Seny docs root). App-wide: epic docs build on it and never repeat it. Be concrete: names, versions, values. Omit sections that don't apply.

```markdown
# Roadmap

Status: <draft | approved (YYYY-MM-DD)>

| # | Epic | Type | Size | Goal | Depends on |
|---|---|---|---|---|---|
| 1 | foundation | epic | M | Base app running and deployed | — |
| 2 | <slug> | epic | <S/M/L> | <one line> | foundation |
| 3 | <slug> | evolution | <S/M/L> | <one line> | — |

## Epic notes
<Up to 3 lines per epic: decisions already taken about it, and pointers to where its detail lives (`product.md#section`, `inputs/<file>.md`). An epic's spec starts from its row and these notes instead of the whole product document.>

### <slug>
- <decision or pointer>

## Later
- <ideas outside the MVP>
```

Each row is an **epic**: one deliverable capability, one branch, one pull request, its own folder in `<docs>/epics/<slug>/`.

Types: `epic` (new behaviour) or `evolution` (how the app is built: `/seny:evolve`).

Size is how much planning the epic needs, not a number of stories (an epic has as many as it needs):

| Size | When | Spec |
|---|---|---|
| S | clear and small: little to decide | short spec, at most one round of questions |
| M | the usual epic | spec with a normal interview |
| L | many decisions or unknowns | deeper interview, open questions, maybe a spike first; split it only if it has parts that could ship as separate pull requests |

No status column: the state derives it from each epic's spec (`todo` without a folder, `done` when every story is done, `in-progress` otherwise). `Depends on` lists slugs (comma-separated), `—`, or `all above`.

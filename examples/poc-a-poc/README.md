# Example: Poc a poc

*Poc a poc* ("little by little" in Catalan) is an imaginary habit tracker for families: an Expo app and a small Hono API in a pnpm monorepo. Its documents were written the way Seny writes them, and the project is frozen halfway through its second epic, so you can see every status at once.

Only the documents are here, not the app's code: they're what this example is about.

## Where it stands

- Planning ran in **seny** mode (the complexity in `product.md` came out medium): product, architecture, design, roadmap and the foundation spec, each approved on its own.
- `foundation` is **done**: built in two implement runs (S1–S3 as a whole, then S4), each with one review and one commit.
- `streaks` (size M) is **in progress**, built story by story as its spec recommends:
  - S1 is `done`: its first review asked for a change, the fix was approved,
  - S2 is `in-progress`, interrupted half-way, with `Notes:` to resume from,
  - S3 is `todo`.
- `family-sharing` is waiting on the roadmap; its screen is already sketched in `design.md`.

## What to look at

| File | Shows |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Project rules with the `## Seny` section, and product rules the reviewer treats as blockers |
| [`docs/project/product.md`](docs/project/product.md) | Product research: vision, users, MVP, and the complexity that chose the planning mode |
| [`docs/project/architecture.md`](docs/project/architecture.md) | Stack, structure, data model, boundaries, key decisions, the `Design:` line |
| [`docs/project/design.md`](docs/project/design.md) | The one design document: tokens, components, navigation map, every screen, flows |
| [`docs/project/roadmap.md`](docs/project/roadmap.md) | Epics in order, with type, size and dependencies |
| [`docs/project/baseline.md`](docs/project/baseline.md) | The all-green baseline recorded by foundation |
| [`docs/epics/foundation/spec.md`](docs/epics/foundation/spec.md) | A finished spec, implemented in two runs |
| [`docs/epics/streaks/spec.md`](docs/epics/streaks/spec.md) | A spec in progress: Codebase, changes on top of the project docs, stories with Approach, Verify, Notes, review records and spike findings |

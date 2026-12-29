---
name: wang-pathfinding
description: "Find deterministic four-neighbor grid A* paths with blocked cells."
---

<!-- wang-library-agent-skill:v1 -->
# wang-pathfinding

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-pathfinding`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `2f7f214b99e569b3a53131b6dfea573bfcbee147` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `pathfinding = { git = "https://github.com/neko233-com/wang-pathfinding", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import pathfinding;`. Do not silently update an existing lock.

## Choose the API

`NewGrid`, `SetBlocked`, `IsBlocked`, `FindPath`

- Set grid bounds/blocked cells explicitly; inspect path result and cost, test blocked or unreachable cases.

## Boundaries

- Grid A* only, not navmesh or multi-agent collision avoidance; bound world/fixture sizes.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Pathfinding.test.wang`.
- Example from repo root: `wang test tests/Pathfinding.test.wang --strict -j 1` and `wang test tests/Pathfinding.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

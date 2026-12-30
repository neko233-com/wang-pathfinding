# wang-pathfinding

English | [简体中文](README-CN.md)

Grid A* pathfinding with Manhattan heuristic and blocked-cell support.

## APIs

- `Grid` construction with blocked cell set
- `FindPath` 4-neighbour A* returning shortest path cost and cells
- Deterministic tie-breaking for simulation

## Test

```bash
wang test libraries/wang-pathfinding/tests/*.test.wang
wang test --native libraries/wang-pathfinding/tests/*.test.wang
```

NewGrid defaults to 1,048,576 cells; NewGridWithBudget lets callers explicitly choose a positive bounded logical-cell count. Invalid dimensions/budget return an empty invalid grid before allocation. SetBlocked is an owning Grid method. A* uses an indexed heap (one live entry per cell, O(log V) decrease-key) with earliest insertion and node-id tie order; score sums use Int64, while path cost is checked Int32-indexed.

# wang-pathfinding

[English](README.md) | 简体中文

网格 A* 寻路，支持曼哈顿启发与阻挡格。

## API

- `Grid` 构建与阻挡格设置
- `FindPath` 四邻域 A*，返回最短路径与代价
- 确定性 Tie-break，适合模拟

## 测试

```bash
wang test libraries/wang-pathfinding/tests/*.test.wang
wang test --native libraries/wang-pathfinding/tests/*.test.wang
```

NewGrid 默认预算 1,048,576 格；NewGridWithBudget 显式设置正数逻辑预算，非法尺寸或超限在分配前返回空网格。SetBlocked 为 Grid 实例方法。A* 使用索引最小堆（每格至多一个活跃条目，降键 O(log V)），同分按首次入堆顺序再按节点编号。

# Plans

Blood 的阶段计划与迭代索引。排期只记录相对顺序与依赖，不排日历日期；每项工作必须可追溯到仓库实际文件。

> 状态标记：`draft`（设计稿，不改代码）· `in-review`（评审中）· `implementing`（实现阶段）· `done`。
> 里程碑纪律：先设计稿、评审通过后才进入实现阶段（见 [iteration-01.md](iteration-01.md) 的里程碑段）。

## Iterations

| 文档 | 范围 | 状态 |
|---|---|---|
| [iteration-01.md](iteration-01.md) | 存储闭包（线性单捕获）、闭包效果行、`@sealed` 语义、range/slice 模式、约束谱系 ADR、发送性契约 | draft（全部处于设计稿阶段） |

## 约定

- 每个任务记录：依赖顺序、涉及仓库位置（`compiler/syntax/`、`compiler/check/`、`compiler/own/`、`docs/guide/*`、eval 门禁）、完成定义（`blood check` / `blood lint` / `blood test` 通过、`compiler/drive/skill_drift_tests.blood` 通过、eval 摩擦测量）。
- 设计稿阶段不改任何代码；文档变更与评审意见以本目录内的文件承载。
- 复盘记录见 [docs/retrospectives/README.md](../retrospectives/README.md)。
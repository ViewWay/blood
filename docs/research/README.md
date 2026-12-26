# Research / 选型对比与 ADR

本目录存放 Blood 仓库的**技术调研文档与架构决策记录（ADR）**。

## 用途

- **选型对比（候选方案与权衡）：** 在提交实现之前，把一个问题空间里的候选方案、各自对项目目标的代价（如 `AGENTS.md` 所述「seconds from edit to complete verdict」、无 lifetime 语法、克隆梯队）摆出来对照，避免直接跳进某个实现。
- **ADR（Architecture Decision Records）：** 记录「为什么这样做」而不是「做了什么」——现状与约束放在 `背景`，备选与放弃理由放在 `候选方案` / `权衡`，最终决定放在 `结论`。

## 约定

- 文件命名：`adr-<编号>-<短题名>.md`，编号从 `0001` 递增。
- 每个 ADR 使用统一结构：`状态 / 背景 / 候选方案 / 权衡 / 结论 / 后续`。
- 结论处标注「**倾向结论，待用户确认**」；只有用户明确确认后，ADR 才算定案，实现工作才应展开。
- ADR 内容必须可追溯到仓库实际文件（以仓库相对路径引用），不得引用不存在的行为或诊断。

## 索引

| ADR | 主题 | 状态 |
|---|---|---|
| [adr-0001-closure-firstclass.md](adr-0001-closure-firstclass.md) | 存储闭包第一类化（capturing closures 可存储） | 倾向结论，待用户确认 |
| [adr-0002-constraint-spectrum.md](adr-0002-constraint-spectrum.md) | 约束谱系统一（`where` trap / `requires`·`ensures` / `verify` 模型检查 / `@budget`） | 倾向结论，待用户确认 |

## 相关文档

- [../style.md](../style.md)（含 `*(target)*` 锁定方向的语义）
- [../guide/ownership.md](../guide/ownership.md)、[../guide/language.md](../guide/language.md)、[../guide/effects.md](../guide/effects.md)
- [../blood-defaults.md](../blood-defaults.md)（默认预算与信任边界）
- [../../pkg/verify/README.md](../../pkg/verify/README.md)（`verify` 验证库）

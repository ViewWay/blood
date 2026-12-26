# 设计稿目录（docs/plans/design）

本目录存放**设计稿**：语言与编译器改动的提案文档。设计稿 ≠ 实现——这里只写语义、
语法草案、检查器规则与迁移/测试计划；**评审通过之前不改任何代码**（见
`docs/plans/iteration-01.md` 里程碑 1→2→3 的串行顺序）。

每篇设计稿须满足：

- 简体中文行文，代码与标识符保留英文；
- 每个论断可追溯到仓库实际文件（引用相对路径，不写虚构行号）；
- 明确「目标 / 非目标」、类型与检查器规则、迁移计划、测试计划（含 `*_tests.blood`
  用例清单）与至少一条「开放问题」交用户裁决；
- 实现阶段 DoD 统一按 `docs/plans/iteration-01.md`：`blood check` / `blood lint` /
  `blood test`、`compiler/drive/skill_drift_tests.blood`、eval 摩擦测量
  （`AGENTS.md` "Eval-gated DX"）。

## 索引

| 稿件 | 覆盖迭代条目 | 依赖 | 状态 |
|---|---|---|---|
| [a1-a2-stored-closures.md](a1-a2-stored-closures.md) | A1 存储闭包（线性单捕获）+ A2 闭包效果行 | 无前置；A2 依赖 A1 的捕获模型 | draft，待评审 |

## 评审流程

1. 用户逐篇给出「确认 / 修订意见」；语法草案（尤其类型写法与捕获字面量）须逐字确认。
2. 评审通过后另行立项实现任务（不自动开始编码）。
3. 实现落地后，对应 `docs/guide/language.md`、`docs/guide/ownership.md`、
   `docs/guide/effects.md` 草案段落转正，删除设计稿中已被实现取代的段落。
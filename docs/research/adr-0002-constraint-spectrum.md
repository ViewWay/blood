# ADR 0002: 约束谱系统一

- **状态：** 倾向结论，待用户确认
- **日期：** 2026-12-26

## 背景

Blood 目前有**四套彼此独立**的「对值/状态施加约束」机制，各自有语法、诊断与执行时机：

1. **精化类型的 trap 语义。** `docs/guide/language.md`：`type Percent = u64 where self <= 100` **在违反时直接 trap**；安全构造走 `Percent.check(n) -> Option`。`docs/style.md`「Illegal states unrepresentable」也鼓励 refined types 表达范围（如 `std.text.Ascii`）。违例不是失败（`fails`）而是陷阱（invariant bug，参照 `docs/style.md`「Lookup, absence, and predicates」的 absence/failure/bug 分层）。
2. **运行时契约子句。** `docs/guide/effects.md` 与 `docs/guide/language.md`：函数可带 `requires cond` 与 `ensures { r => cond }`，它们是**运行时契约**（`AGENTS.md`「Effects & honest boundaries」明确：「`requires`/`ensures` are runtime contracts」——不得在其上超卖静态保证）。
3. **模型检查与证明判定。** `pkg/verify/README.md`：`verify.spec<M, S, A>` 绑定模型，`Model.check` 在每个可达状态上检查安全不变量（`[]P`），liveness 引擎经 Tarjan SCC 决定 `Eventually`/`Always`/`LeadsTo` 等时序性质；所有引擎汇入统一的 `Proof<A>` 判定（`Proved` / `Bounded`（永不是证明）/ `Sampled`（只是证据）/ `Violated` / `Unknown`），失败带 `FailureId` + `Witness<A>` 可回放。
4. **步数预算。** `docs/blood-defaults.md`（Budgets）：编译期代码默认 **5000 万步 / 100 万次分配**上限（可提到 5 亿步 / 1000 万分配），运行时越界触发 `step_budget_exceeded` 等 trap；`pkg/verify/budget_tests.blood` 还用 `@budget(max_heap_allocs: 0)` 锁定零分配路径。

四者各答一个问题（值域合法？前置后置成立？每个可达状态成立？会不会算不完？），但语法词汇都是「谓词」：`self <= 100`、`cond`、`r => cond`、模型里的 `[]P`。用户和 agent 每换一层就要换一套写法与心智模型；同一不变量（如「balance 非负且 <= 上限」）可能同时出现在 refined type、`ensures`、`Model.check` 里，三处漂移无一致性检查。

## 候选方案

### 方案 A：三者共享同一纯读谓词语言

定义一门**纯读谓词子语言**（只读访问、无副作用、无 `needs` 调用——与 `docs/guide/effects.md` 已有的 catch guard 纯读约束同族：`invalid_pattern_guard` 禁止赋值/突变/move/`defer`/`fail`/`needs` 调用），四个机制都以此为唯一谓词来源：

- 精化类型 `where` 子句、`requires`/`ensures`、`verify` 的 `Model.check`/`Temporal.properties`、`@budget` 之外的量词表达式，全部写成同一种谓词语法；
- 执行时机仍是各层语义：编译期 eval（受 50M 步预算约束）、运行时契约检查、模型检查的逐状态求值——**统一表达，不统一执行**；
- `Proof<A>` 继续作为判定汇总层；静态可判定为真的谓词可以在编译期标注，但不得超卖（`AGENTS.md`「Never oversell boundaries」）。

### 方案 B：各自独立

维持四套机制独立演进，仅在文档层面互相引用。

- 优点：每层自由选择表达力（`verify` 可用全量 Blood，`where` 可保持极小），无跨层编译器耦合，落地成本最低。
- 代价：同一不变量四处重写、无漂移检测；agent 学习面是四套语法（与 `AGENTS.md`「Eval-gated DX」目标相悖）；`requires`/`ensures` 与 refined type 的语义边界（违例是 trap 还是 `fails`）容易误用——而 `AGENTS.md` 明确要求诚实边界，误卖静态保证是文档已经点名要防的错误。

## 权衡

| 维度 | A：共享纯读谓词语言 | B：各自独立 |
|---|---|---|
| 不变量单一定义点 | 是：同一谓词可在多层复用 | 否：四处重写，漂移无检测 |
| verdict 时间 | 谓词求值复用现有编译期 eval（已有 50M 步预算护栏） | 无新增成本 |
| 学习成本（agent evals） | 一套谓词语法 | 四套语法 |
| 表达力上限 | 受纯读子语言限制；`verify` 复杂模型逻辑仍可写普通 `fn` 供 `Model.check` 调用 | 每层最自由 |
| 诚实边界风险 | 需在工具链上保证「编译期验证过」与「运行时契约」标注可区分 | 靠文档纪律 |
| 实现风险 | 统一 AST 与求值器的迁移面；跨层诊断重编号 | 无 |

关键判断：方案 A 的「统一表达、不统一执行」保留了各层语义差异（trap / `fails` / `Proof` 判定 / 预算 trap 各自保留），只消灭重复的谓词语言与漂移空间，不试图把运行时契约升格为静态证明。

## 结论

**倾向结论，待用户确认：选方案 A——定义一门共享的纯读谓词语言，`where` 精化类型、`requires`/`ensures`、`verify` 的 `Model.check`/时序性质与编译期预算路径统一以此为谓词来源；执行时机与判定语义（trap、`fails`、`Proof<A>`、`step_budget_exceeded`）保持各层独立，不做统一执行。**

约束条件：

- 谓词子语言必须保持纯读（无赋值、突变、move、`defer`、`fail`、`needs` 调用），与现有 `invalid_pattern_guard` 的纯读纪律一致。
- 静态可判定性与运行时契约的标注必须可区分，遵守 `AGENTS.md`「Effects & honest boundaries / Never oversell boundaries」；`requires`/`ensures` 在可静态判定前仍按运行时契约表述。
- 编译期求值继续受 `@budget` 预算体系约束（默认 50M 步上限不放松）。

## 后续

- 用户确认后，先做谓词子语言的语法草案与 `verify` 侧 `Model.check` 迁移样例，再定编译期 eval 集成顺序。
- 评估与 ADR 0001（存储闭包）的交集：若谓词语言允许命名辅助 `fn`（纯读），其可存储性与 closure 光谱规则需对齐。
- 落地时同步更新 `docs/guide/effects.md`、`docs/guide/language.md` 与 `pkg/verify/README.md` 的交叉引用，避免文档漂移（`AGENTS.md`「Docs in the code」）。

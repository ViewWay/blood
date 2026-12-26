# Iteration 01 — 闭包第一类化、密封与契约设计稿

Status: in_progress（设计稿已全部产出；A1 实现阶段已按 5 步拆分启动，第 1 步语法层切片已完成并通过门禁）

本轮迭代覆盖六个条目：A1 存储闭包（线性单捕获）设计稿与语法草案、A2 闭包效果行、B1 `@sealed` 语义设计、B2 range/slice 模式、C1 约束谱系 ADR 评审、C2 发送性契约草案。**里程碑顺序：先产出设计稿（不改任何代码），评审通过后再进入实现阶段。**

## 背景（可溯源）

- 闭包当前只能直接进调用（`T -> R`），可存储的 `fn(T) -> R` 不能捕获：`docs/guide/ownership.md` 规则 13（`unsupported:closure`、`second_class_closure`）与 `docs/style.md` §1 "Callables"（`A -> B` for borrowed, non-escaping callbacks）。
- 闭包类型已有子句位（`from { .. }` then `fails E`，`docs/guide/language.md` §Functions, failures, closures），但没有逐效果行的声明形式。
- `@sealed` 是 `docs/style.md` §2 Visibility "Planned *(target, locked)*" 段锁定的方向（sealed traits and services）；`skills/blood/references/language.md` 同样预告 `@sealed`。
- 可见性翻转 pass `flip-visibility` 已在编译器中预留并禁用：`compiler/rewrite/pass.blood`（`.FlipVisibility, "flip-visibility"`）、`compiler/rewrite/vis.blood`、`compiler/drive/cli/rewrite.blood`（`FLIP_VISIBILITY_DISABLED`）；`docs/guide/upgrading.md` §4 与 `releases/v0.0.23.md` 明确 "reserved for a future cutover"。`@sealed` 设计必须先于该翻转落地。
- range/slice 模式当前不存在：`docs/guide/language.md` §Pattern matching 写明 "no range/slice patterns"。
- 契约原语已有雏形：`requires`/`ensures`（`docs/guide/language.md` §Functions）、细化类型 `type Percent = u64 where self <= 100`（同文件 §Types）。
- 发送性现状：`Portable`/`Shareable`/`Scoped` trait 家族与 `@thread_pinned` *(target)*（`docs/style.md` §1 "Thread-pinning"）；`releases/v0.0.23.md` 有 `objc.SendableRetained<T>` 改为 `!Shareable` 的先例。

## 任务与依赖顺序

阶段一（设计稿，互相独立可并行评审）：A1 → A2（A2 依赖 A1 的捕获模型）、B1、B2、C2；C1（ADR 评审）独立。阶段二（实现）依赖：A2 依赖 A1 实现；B1 实现完成并裁决后再启动 `flip-visibility` 启用计划。

### A1 存储闭包（线性单捕获）

- **内容：** 设计稿一份 + 语法草案一份。目标：允许闭包捕获至多一个线性值并被存储（突破 `second_class_closure` 拒绝），明确 capture 的借用/移动语义、drop/`defer` 清理路径，以及与现有 sink API（`move` 参数进 sink）的关系。
- **依赖顺序：** 无前置；是 A2 的前置。
- **涉及仓库位置：** 语法与解析参考 `compiler/syntax/`（闭包解析现状见 `compiler/syntax/parse_closure_tests.blood`）；所有权拒绝现状见 `compiler/own/`（如 `callback_*` 测试）；检查侧证据在 `compiler/check/call_closure_*_tests.blood`；语法草案同步落到 `docs/guide/language.md`、`docs/guide/ownership.md` 草案段落。
- **完成定义：** 设计稿评审通过；语法草案通过用户确认。实现阶段 DoD（进入实现后才执行）：`blood check` / `blood lint` / `blood test` 通过，`compiler/drive/skill_drift_tests.blood` 通过，eval 摩擦测量按 `AGENTS.md` "Eval-gated DX" 条目执行（hard-reject vs. warn-and-normalize 以实测摩擦为准）。

#### A1 实现阶段拆分（2026-12-26，依据实现调研）

全量 A1 经实现调研确认跨 syntax/meta/codec/eval/print/lsp/resolve/check/cfg/own 十个子系统（保守 30–50 文件），关键硬点：Move 捕获在 `cfg/expand_cfg/closures.blood` 的 `x_merge_closure_cap` 直接 fail（现有捕获模型仅 View/Mut 栈式环境）；own 的线性标志来自名义类型 memo，内建 TyNode 无接入点。拆分为 5 步：

1. **语法层（✅ 已完成 2026-12-26）：** `TypeHead.Closure` + `SurfaceTypeKind.StoredClosure`、解析 `closure(T) -> R`（含 `from { }`/`from { cap }` 槽）、resolve 层 fail-closed（`stored_closure_type_unsupported` / `stored_closure_capture_unsupported`）、parse 层拒绝 needs/fails 行（`stored_closure_effects_unsupported`）。10 文件 +67/-3，新增 9 条解析测试；门禁复核全绿：check ok、lint advice 427=基线、新测试 9/9、parse_closure 15/15、strict 52/52、call_closure 6/6+7/7。诊断以 `word_reject(UnsupportedType)` 文本承载（不扩 `blood.Code` 枚举，避免 taught-form 级联义务）。
2. meta 变体 + codec TY_TAG + eval schema（机械面广，独立一票）。
3. 捕获模型（`x_merge_closure_cap` 放开 Move + `std.meta.Closure` 捕获槽）。
4. own linear memo 接入 + check 消费语义 + 新诊断四件套。
5. 运行时表示与 codegen（fn ptr + env）。

#### 第 2 步执行结果（2026-12-26）：外部硬阻塞，零 diff 撤回，改道 B1

- **阻塞机制（已读码+stash 隔离验证）：** pinned 0.0.23 seed 二进制的 stubbed host op `ty_node`（`compiler/eval/interp_host.blood`）硬编码 TyNode 24 变体布局；仓内给 `std.meta.TyNode` 加任何变体后，@derive 展开经 `compiler/eval/meta_adapt` 的 `ma_host_op_conflict` 全线 Gap（230 个定义被拒，与 codec 改动无关）。这是 `docs/compiler-workflow.md`「New syntax waits for a release」的 meta 类型版约束。
- **解锁条件：** 下一 blood release 的 interp_host 认识新变体后 re-pin seed。
- **可复用设计结论（第二遍直接用）：** ① 变体建议 `TyNode.StoredClosure { ty: std.meta.FnType }`（from 恒 unwritten，复用 subst_fn_ty/codec Fn 形状）；② codec `TY_TAG_STORED_CLOSURE = 19`，**无需 bump 线格式版本**——旧缓存不可能含 tag 19，旧二进制读到走 `_ => fail Malformed` 显式失败非误读（已读 try_read_leaf 核实）；③ pack_derive/builder subst/dispatch 均与 Fn 合臂；④ 剩余穷举面会被编译器逐个点名（check --all-errors 一次扫出）：eval/schema、eval/plan*、print、lsp/index、emit/cdylib_header。
- **改道决策：** 第 2 步挂起（blocked），实现顺序改为 B1 @sealed 切片（compiler-only，不触 std.meta 布局，不受 seed 约束）。


### A2 闭包效果行

- **内容：** 设计闭包类型上的效果行声明：每个闭包字面量如何携带 `needs`（服务行）与 `fails`（错误集），与调用点推断（`compiler/check/` 闭包推断）如何统一；不引入 `_exn`/`io_` 式后缀（`docs/style.md` §1 原则 3）。
- **依赖顺序：** 依赖 A1 的捕获模型（效果行要说明捕获值的效果是否外溢）。
- **涉及仓库位置：** `compiler/check/`（效果与调用推断）、`compiler/own/`（捕获的借用约束）、`docs/guide/effects.md` 与 `docs/guide/language.md` 草案段落、eval 门禁。
- **完成定义：** 同 A1（设计稿评审 + 实现阶段 `blood check`/`blood lint`/`blood test`/`skill_drift_tests`/eval 摩擦测量）。

### B1 `@sealed` 语义设计（先于 visibility flip）

### B1 `@sealed` 语义设计（先于 visibility flip）——切片实现已落地（2026-12-26）

实现进度：属性解析 + wire（TRAIT_SEALED/SERVICE_SEALED marker）+ def/sig 字段 + `sealed_impl` enforcement（`check_impl_orphan`，外部 sealed trait 拒 impl）已落地并过门禁；service 的 `sealed_layer` 为 fail-closed TODO（模型 A workspace 身份裁决未做，见设计稿 §8.1）；`blood.Code` 枚举路线未做（诊断以 word_reject 文本承载）。细节见 `docs/evidence/evidence-log.md` EV-14~19。

- **内容：** 定义 `@sealed` 对 `trait` 与 `service` 的精确语义（包外可否 `impl`、`layer` 覆盖边界），并裁决它与 "service 是开放接口"（`layer` 默认可替换，见 `docs/style.md` §3 "Service layer names"）的语义冲突。产出裁决结论与规格草案。`flip-visibility` 启用计划在本条裁决后另行立项。
- **依赖顺序：** 无前置；必须先于 `flip-visibility` 启用（二者同改可见性语义）。
- **涉及仓库位置：** `docs/style.md` Planned 段为单一 owner；`docs/guide/language.md` 与 `skills/blood/references/language.md` 同步；实现落 `compiler/check/`（可见性/查找 owner）与 `compiler/syntax/`（属性解析）；`compiler/rewrite/vis.blood` 中的翻转预留做兼容性核对。
- **完成定义：** 裁决结论获用户确认；实现阶段 DoD 同上（含 `skill_drift_tests` 与 eval 摩擦测量——`@sealed` 属 taught form）。

### B2 range/slice 模式

### B2 range/slice 模式——A 半（range）已落地（2026-12-26）

实现进度：range 模式 parse/resolve/check 三层全通（`PatTestOp.Range` 两级比较、decide 区间分支、useful `Ctor.IntRange` 区间覆盖穷尽性），12 条新测试全绿；裁决限定端点为整数字面量双端，命名常量/开放端待 meta 端点 Const/Option 化（与 A1 第 2 步同批等 release）；slice 模式：parse/resolve/check 决策树已全落地，元素值子模式通用化（字面量/嵌套经 pat_walk_cols 笛卡尔合并）+ 22 条测试全绿；根因级修复 pat_prefix 缺 VStep.Index 臂的 decide 无限循环。VM 面：嵌套 slice FIXED（pat_place 追加修复）、i64/variant 单臂实测正确、双值测试臂 PENDING（发射生命周期 rule-11，设计说明已固化）；`..rest` 等 cfg.Step tail-slice 步；signed 全域穷尽性（列 Open，匹配语义已正确）。证据 EV-20~43。

- **内容：** 为 `match`/`is` 设计 range 模式（如 `0..n`、`1..=n` 语义与 `for` 循环对齐，`docs/guide/language.md` §Loops）与 slice 模式（头部绑定/剩余），明确与守卫（guards only read）及穷尽性检查的交互。
- **依赖顺序：** 无前置。
- **涉及仓库位置：** `compiler/syntax/`（模式解析）、`compiler/check/`（穷尽性）、`docs/guide/language.md` §Pattern matching 草案段落、eval 门禁。
- **完成定义：** 同上通用 DoD。

### C1 约束谱系 ADR 评审

- **内容：** 对 `requires`/`ensures`（运行时契约，`docs/blood-defaults.md` 与 `docs/guide/language.md`）与细化类型 `where` 子句（编译期 trap）两类约束的谱系（谁产生、谁消费、诊断归属）写 ADR 并组织评审。要点：约束是否可传递、失败时诊断归 `compiler/diag` 哪一层。
- **依赖顺序：** 无前置；其结论约束 C2 的措辞。
- **涉及仓库位置：** ADR 文档放本目录或 `docs/adr/`（新建）；证据源 `docs/guide/language.md` §Functions、`compiler/check/contracts/`；评审按 `AGENTS.md` "Architecture, owners & PR review" 走 `docs/invariants.md` owner 检查。
- **完成定义：** ADR 评审通过（用户确认裁决项）；实现阶段 DoD 同上。

### C2 发送性契约草案

- **内容：** 把 `Portable`/`Shareable`/`Scoped`（及 *(target)* `@thread_pinned`、`@crossing(...)`）写成一份统一的发送性契约草案：哪些类型可跨 `fork` 边界、`Shared<T>`/`Channel` 的线性发送义务（`docs/guide/ownership.md` §Linear types）、先例引用 `objc.SendableRetained` 的 `!Shareable` 调整（`releases/v0.0.23.md`）。
- **依赖顺序：** 措辞受 C1 结论影响（契约是运行时还是编译期裁决）。
- **涉及仓库位置：** `docs/guide/concurrency.md`、`docs/guide/ownership.md`、`docs/style.md` §1 "Thread-pinning"；实现侧 `compiler/check/conc/`；eval 门禁。
- **完成定义：** 草案评审通过；实现阶段 DoD 同上。

## 里程碑

1. **设计稿里程碑（本迭代全部产出，不改代码）：** A1 设计稿+语法草案、A2、B1、B2、C1、C2 文档齐备并提交评审。
2. **评审里程碑：** 用户对每项设计稿给出确认或修订意见；B1 必须在此裁决 `@sealed` 与开放 service 语义的冲突。
3. **实现里程碑（评审通过后另行立项）：** 按依赖顺序进入代码：B2 → A1 → A2 → B1 →（B1 裁决后）`flip-visibility` 启用计划 → C1/C2 对应文档与检查器改动。每项实现各自满足完成定义后并入。

## 排期原则

只给相对顺序与依赖，不给虚构日期。阶段内无依赖的条目（B2、C1、C2 的草案、A1）可并行推进；跨阶段严格按里程碑串行。
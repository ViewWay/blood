# ADR 0001: 存储闭包第一类化

- **状态：** 倾向结论，待用户确认
- **日期：** 2026-12-26

## 背景

Blood 今天的闭包是「两等」的：能捕获环境的闭包（`{ x => x.ok }`、`{ (a: T, b: T) -> Ordering => ... }`）只能**直接进入调用**；一旦要被存进字段、`Vec` 或返回值，就只能退化为不捕获的函数指针 `fn(T) -> R`。

仓库内的证据：

- `docs/guide/ownership.md` 规则 13：「Capturing closures go straight into calls (`T -> R`)；only functions and other closures can be stored, as `fn(T) -> R`（`unsupported:closure`、`second_class_closure`）。」
- `docs/guide/language.md`（Functions, failures, closures 一节）：「A stored closure (`fn(T) -> R`) can't capture.」
- `docs/style.md`（Callables）：「`A -> B` for borrowed, non-escaping callbacks（never store capturing closures）；`fn(A) -> B` for capture-free code pointers。」

现有 stdlib 已经围绕这条规则长出了**绕行（sink 式）API**：当一个调用点确实需要「把一段带状态的逻辑交给容器处理」，API 通过接收 `move` 容器本身来回避存储闭包，例如 `docs/guide/ownership.md` 线性类型一节列出的 `Vec.drain_with(move v) { move x => ... }`。这类 API 把「闭包 + 数据」的调用顺序固化在签名里，调用方无法自由地保存回调再择机调用（事件回调、比较器、访问者、延迟任务等场景都要自行造函数指针表或手写状态机）。

相关约束（来自 `AGENTS.md` 的项目目标与既有规则）：

- 项目目标是 **edit 到完整 verdict（类型、ownership、reaching tests）秒级**；`README.md` 强调增量检查（一次一行改动约 0.2s）。
- ownership 体系明确 **no lifetime syntax**（`docs/guide/ownership.md` 开头），闭包第一类化不得引入 lifetime 参数。
- 克隆梯队（clone ladder）是显式成本模型：借用 → move 进单调用点 sink → `.to_owned()` / `.clone()`（`docs/guide/ownership.md`）。
- 零隐藏引用计数：`docs/blood-defaults.md`（Memory）与 `docs/guide/ownership.md`（Zero-RC buffers）规定只有 `Shared`、`Channel`、`Sink` 等显式类型允许原子计数。

## 候选方案

### 方案 A：线性单捕获存储闭包

引入一种**可存储、可捕获、所有权线性**的存储闭包类型（暂称 `closure(T) -> R`，命名待定）：闭包捕获的环境以单一 `move` 所有权进入闭包对象；存储闭包像 `Task<T, E>`、`std.os.Fd` 一样是 `linear` 值，调用即恰好消费一次，无消费路径须显式释放或丢弃为 `?Discard`。不捕获的 `fn(T) -> R` 保持现状；`A -> B` 借用回调也保持现状，三者构成明确的 callable 光谱。

- 环境释放点就是闭包消费点：单一 `move` 捕获 = 无共享借用逃逸，不需要 lifetime 语法。
- 与 clone ladder 第 2 层（move 进单调用点 sink）同构——只是把「sink」从具名 API 提升为语言值。
- 诊断 `second_class_closure` 对新写法停发，最终退役（见后续）。

### 方案 B：捕获列表显式化

让存储闭包显式声明捕获模式（借捕获 / 移捕获），允许存储借捕获闭包，由借用检查器保证被借环境存活——即把存储闭包纳入 origins/lending 体系（`docs/guide/ownership.md` 的 Owner/View/Holder 词表）。

- 优点：表达力最强（存储只读回调不复制环境）。
- 代价：需要回答「借捕获闭包存进字段或 `Vec` 后，环境在哪一层存活」——这几乎必然把环境生命周期暴露到类型或签名层面，直接与 **no lifetime syntax** 冲突；checker 还要跨语句追踪闭包对象持有的贷款（现状规则 3「Loan ends at holder's last use」只在局部成立），verdict 时间风险最大。

### 方案 C：维持现状，靠 sink API 覆盖

不做语言改动；继续按需给 `Vec`、`Map` 等容器加 `*_with(move ...)` 式 sink API（`Vec.drain_with` 已是先例）。

- 优点：零编译器成本、零 verdict 时间风险，完全符合现有检查器。
- 代价：每个新场景都要一个新 API（`AGENTS.md`「One canonical thing」受压）；用户侧无法组合出 sink API 没覆盖的模式（存回调、回调表、跨任务回调）；`second_class_closure` 背后的能力缺口长期存在，只能靠 `pain` issue 账本记录（`AGENTS.md`「Ledgers」）。

## 权衡

| 维度 | A：线性单捕获 | B：捕获列表显式化 | C：维持 sink API |
|---|---|---|---|
| verdict 时间（秒级目标） | 一次 move 消费，检查器改动局部 | 跨语句贷款追踪，风险最大 | 无变化 |
| lifetime 语法 | 不引入 | 很可能被逼引入 | 不引入 |
| 表达力（存回调、回调表） | 覆盖多数场景（环境随闭包转移） | 最强 | 最弱，靠逐个 API 补 |
| 与 clone ladder 一致性 | 同构第 2 层，语义顺滑 | 引入「隐式借用存储」新概念 | 沿用现状 |
| 隐藏引用计数 | 无（环境 move，无计数） | 若借环境失败退回克隆则隐性成本 | 无 |
| 迁移成本 | stdlib sink API 需分批迁移 | 迁移面最大 | 无，但缺口持续累积 |

## 结论

**倾向结论，待用户确认：选方案 A（线性单捕获存储闭包），分阶段落地。**

分阶段：

1. **阶段一（语言核）：** 定义线性存储闭包的调用/消费/释放语义与所有权规则（追加进 `docs/guide/ownership.md` 规则族），编译器支持「捕获单一 `move` 环境 + 存入字段/`Vec` + 择机 `move` 调用」；`second_class_closure` 对新写法停发，改发迁移提示。
2. **阶段二（stdlib 迁移）：** 以 `Vec.drain_with` 为模板，评估哪些 sink API 换成接收存储闭包的通用形式；沿用 clone ladder 词汇与「The verb predicts ownership」（`docs/style.md`）给新动词命名。
3. **阶段三（退役）：** 预 alpha 零后向兼容（`AGENTS.md`），一次性删除 `second_class_closure` 诊断与旧绕行 API，sweep 调用方与文档。

每个阶段都必须在实测 verdict 时间（`blood check` / `blood test` 增量路径，`AGENTS.md`「Measure first」）不破秒级目标的前提下推进；若借捕获需求真实出现，另开 ADR 评估受控子集，而不是在本 ADR 内扩口径。

## 后续

- 用户确认结论后，提交 GitHub `pain` issue 记录 `second_class_closure` 能力缺口与迁移触发点（`AGENTS.md`「Ledgers」）。
- 阶段一落地前先写编译器侧设计稿（closure 表示、linear 释放路径、诊断文案），并按 `AGENTS.md`「Eval-gated DX」跑 agent evals 验证新 callable 光谱的教学成本。
- 与 ADR 0002（约束谱系统一）无直接耦合，可独立推进。

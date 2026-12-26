# C2 设计稿：发送性契约（Sendness）

Status: draft（设计稿阶段，不改代码）
Spec 来源: docs/specs/language-design-specs.md 条目 7（Shareable/Portable 语言级发送性契约）与条目 8（wasm 阻塞语义编译期拒绝或警告）
Iteration: docs/plans/iteration-01.md C2

## 1. 现状核实（可溯源）

- **文字规则**：`docs/guide/concurrency.md` §Parallel CPU work："Workers reach only `shareable` services and state (`Mutex`, `Atomic`)。Channels, locks and most `std.sys` I/O lend the slot while threads remain; most `std.os`, `Bytes.read_from_fd` and C calls don't." —— 发送性判定目前是文档文字 + trait 标记组合约定，无编译器统一点检查条目。
- **trait 定义**：`std/copy.blood` 以事实标记 trait 定义 `std.Portable` / `std.Shareable`（无方法、"meets it by its parts, never by an impl"，与 `std.Discard`/`std.Storable` 同族注释）；`std/sys.blood` 注明 `std.Pinned` 使类型 `!Portable && !Shareable`。
- **修复先例**：`releases/v0.0.23.md`——"`objc.SendableRetained<T>`: now `!Shareable` (still `Portable` and `Scoped`)；call `objc.sendable_retain_clone` to transfer another handle across tasks"，同版移除了 `AlwaysShared` 例外。证明标记 trait 的误标会被当 bug 修复、且修复路径是显式转移 API 而非放宽 trait。
- **消费者现状**：`docs/guide/concurrency.md` §Channels——`Channel<T>` 要求 `T: ?Discard + std.Portable`；`std/sync/atomic.blood`、`std/sync/mutex.blood`、`std/sync/shared.blood` 是 `Atomic`/`Mutex`/`Shared` 的 owner；`std/tasks_tests.blood` 已出现 `T: ?Discard + std.Portable + std.Shareable` 约束的辅助签名（如 cancel-source 测试）。
- **Thread-pinning 计划**：`docs/style.md` §1 "Thread-pinning"——现状内嵌 `priv _pin: std.Pinned`，*(target)* 裸 `@thread_pinned` 属性。
- **检查器目录**：`compiler/check/conc/`（`timeout.blood`、`unwind.blood`）与 `compiler/check/conc_tests.blood` 是并发检查的现 owner。

## 2. 草案：Shareable/Portable/Scoped 升级为 std 正规标记 trait

### 2.1 三 trait 的语义定义（升格后）

- `std.Portable`：值可跨任务边界按字节表示转移（fork 参数、`Channel` 消息、`Shared` 装箱内容）。由成员递归推导（by its parts），用户不得手写 `impl`——与 `std/copy.blood` 现有纪律一致。
- `std.Shareable`：值可被多线程并发持有（`&T` 同时存活）。同样 by parts。`Mutex<T>`/`Atomic<T>` 使被包类型获得 Shareable 视图，但 `Mutex<T>` 自身的 `T` 无需 Portable 之外的约束（现状不变）。
- `std.Scoped`：值可跨 scope 边界借用存活（scoped `fork` 借用捕获的前提），scope 退出即失效；`releases/v0.0.23.md` 的 SendableRetained 仍为 `Scoped` 是佐证。
- 升格动作：三个 trait 从"库内事实标记"成为 `@prelude` 文档化能力（`std/copy.blood` 已是 `@prelude`），新增编译器检查器消费它们（§3/§4）；**不放宽** `docs/style.md` Lookup and sealing 段的 std vouching 机制（spec 条目 7 边界）。
- `@thread_pinned`（*target*）落地路径沿用 `docs/style.md` 注记：seed bump 前不删 `std.Pinned`；`@thread_pinned` 是产生 `!Portable && !Shareable` 的新语法面，不是第三个 trait。

### 2.2 违标处理原则

沿用 `objc.SendableRetained` 先例：发现误标（如 FFI 句柄被推导为 Portable）走**显式转移 API + 收紧标记**，不引入 `AlwaysShared` 式例外（该例外已在 v0.0.23 移除）。

## 3. fork / par_map 闭包捕获的静态检查规则

### 3.1 检查点定义

越界点集合：`fork { .. }`、`all`/`race`/`race_ok` 各臂、`par_map`/`par_for`/`par_map_dynamic`/`par_for_chunks_mut` 的闭包 `f`、`std.tasks` 新生任务入口。检查三类义务：

1. **捕获义务**：闭包捕获的每个值——`move` 捕获须 `Portable`；借用捕获须 `Shareable`（并发读）且 lender 是 `Scoped` 存活路径（scope join 保证）。对 `par_map` 闭包另加：不能捕获非 `Shareable` 的可变外部状态，改用 chunk 参数（`par_for_chunks_mut` 已示范 disjoint mut slice 通道）。
2. **返回义务**：`fork` 返回 `Task<T, E>` 的 `T`、`E` 须 `Portable`（结果跨边界回收）。
3. **服务义务**：闭包体调用的每个 `needs` 服务须属 shareable 服务面（`docs/guide/concurrency.md` 现有文字"Workers reach only shareable services and state"的编译器化）；`std/tasks_combinators_tests.blood` 已测试 "run_workers implicitly captures Shareable ambient services (Libc, Fs, Stdio)"——说明服务面判定已有运行时佐证，本稿把它前移到编译期。

### 3.2 与 A1 的协同（依赖声明）

本检查依赖 **A1 存储闭包（线性单捕获）** 的捕获模型（`docs/plans/iteration-01.md` A1；`docs/specs/language-design-specs.md` 条目 1）：A1 把闭包定义为由捕获内容构成的普通值、借用捕获使闭包成为 holder。本稿的"捕获义务"直接复用 A1 的捕获集合表示与 holder 规则：A1 未落地前，可捕获闭包只能直接进调用（`docs/guide/language.md` §Functions, failures, closures；`compiler/own/closure_capture_held_tests.blood` 现状），检查器只需处理函数参数形态的 `f`。实现顺序上 A1 先行或同批落地；若 C2 先行，范围裁剪为"仅函数/无捕获闭包"并在 A1 落地时扩到捕获义务。

### 3.3 诊断

编译期拒绝，诊断包含：越界点（fork/par_map/Channel/Shared）、值类型、缺失 trait、建议（`.clone()` 成 Portable 值、`Mutex`/`Atomic` 包装成 shareable 状态、`@thread_pinned` 说明不跨界）。诊断 owner：`compiler/check/conc/`，规则码入 `RULE_META`（`docs/style.md` §7）。草案名：`not_portable_across_fork`、`not_shareable_capture`、`service_not_shareable`、`task_return_not_portable`。

## 4. wasm 阻塞调用的编译期拒绝或警告机制

- **依据**：`docs/guide/concurrency.md` 开头 wasm 段——wasm 上任务轮流执行；无界 `Channel.recv` 若依赖更晚的任务则永不返回（即便 `with_timeout` 内），`recv_timeout` 立即给 `Timeout`；`sleep` 可阻塞。spec 条目 8 要求编译期诊断，且按 `AGENTS.md` "Eval-gated DX" 决策 hard-reject vs warn。
- **基于能力层区分**：阻塞判定绑定 `std.tasks.Tasks` 能力层——代码已 `needs { std.tasks.Tasks }` 才可能出现任务间等待；对 wasm32 目标（`docs/targets.md` 的 target 值），检查器在调用点分类：
  - **硬阻塞集（候选 hard-reject）**：无界 `Channel.recv`、依赖其他任务推进的 `wait_any` 形态。这些在 wasm 上语义上是死等，warn 只会把错误推迟到运行时悬挂——倾向 hard-reject。
  - **立即返回集（不诊断）**：`recv_timeout`、`wait_timeout`、`Semaphore.acquire` 的 `_timeout` 形态（`docs/guide/concurrency.md` §Scoped tasks/Cannels）——语义已给出 wasm 出口。
  - **可阻塞但有出口集**：`sleep`、可被 cancel 唤醒的等待。倾向 warn-and-normalize，提示替代 API。
- **裁决框架**：hard-reject vs warn 最终按 `AGENTS.md` Eval-gated DX——在 agent evals 上测两类摩擦（误报打断合法 wasm 代码 vs 悬挂 debug 成本），以"实测 eval 摩擦 vs 编译器成本"定档；实现阶段先以 lint（warn）落地，附 eval 记录后再决定升为 hard-reject（spec 条目 8 验收指标 2）。
- **作用域**：仅 wasm32 目标；native 零诊断（spec 验收指标 1）。诊断入 `compiler/lint/`，草案名 `wasm_blocking_call`。不改 wasm 运行时调度模型（spec 边界）。

## 5. 迁移步骤

1. 文档先行：`docs/guide/concurrency.md` 把"shareable services and state"文字链接到本稿与 spec 条目 7；`docs/guide/ownership.md` §Linear types 补跨边界义务段。
2. `std/copy.blood`：三个 trait 的 `///` 文档升格为契约定义（行为不变，零 API 变化）。
3. 检查器：`compiler/check/conc/` 增三类越界点检查（先函数/无捕获闭包形态，A1 落地后扩捕获义务）。
4. wasm lint：`compiler/lint/` 增 `wasm_blocking_call`（warn 档起步，`--target wasm32` 门控）。
5. `@thread_pinned` *(target)* 属性解析（`compiler/syntax/`）与 `std.Pinned` 退役另行立项（`docs/style.md` 注记的 seed bump 前不删）。
6. eval 摩擦测量（`AGENTS.md` Eval-gated DX）决定 wasm 档位与诊断文案；`blood-dev check-examples`、`skill_drift_tests.blood` 同步。

## 6. 测试计划（>=8）

1. `compiler/check/conc/fork_capture_tests.blood`：`move` 捕获 `Portable` 值过 `fork` 通过。
2. 同文件：`move` 捕获 `!Portable` 值（如 `std.Pinned`/`SendableRetained` 类 FFI 句柄）报 `not_portable_across_fork`，建议文本含 `objc.sendable_retain_clone` 先例式指引。
3. 借用捕获 `Shareable` 状态（`Atomic`/`Mutex`）跨 scoped `fork` 通过（对齐 `std/tasks_tests.blood` 现有 borrow-across-fork 用例）。
4. 借用捕获非 `Shareable` 状态报 `not_shareable_capture`，建议指向 `Mutex`/`Atomic` 包装。
5. `par_map` 闭包捕获可变非 shareable 状态拒绝；改写为 `par_for_chunks_mut` chunk 参数的等价样例通过。
6. `Channel<T>` 约束：`!Portable` 的 `T` 在 `try_send(move item)` 处拒绝；`Shared.new(v)` 对 `!Portable` 的 `v` 拒绝（spec 条目 7 验收指标 1 的三类越界点补全）。
7. `Task` 返回义务：`fork { .. }` 产出 `!Portable` 结果值报 `task_return_not_portable`。
8. 服务义务：fork 体内调用非 shareable 服务（如独占 `std.os` 形态）报 `service_not_shareable`；shareable 服务面（Libc/Fs/Stdio，`std/tasks_combinators_tests.blood` 所列）通过。
9. wasm lint：同一文件 native 零诊断、`--target wasm32` 出 `wasm_blocking_call`；`recv_timeout`/`wait_timeout` 调用在 wasm 下零诊断。
10. 修复路径测试：`objc.sendable_retain_clone` 转移句柄跨任务通过（守住 v0.0.23 先例不回退）。

## 7. 开放问题（>=3）

- **O1 与 C1 措辞依赖**：发送性义务是编译期裁决还是运行时契约？`docs/plans/iteration-01.md` C2 注明"措辞受 C1 结论影响"；本稿按编译期拒绝起草（trait 标记是编译期能力），若 C1 裁决 `requires`/`ensures` 路线承担部分义务，需把"服务义务"的粒度改为契约子句。
- **O2 `Scoped` 是否进入检查器**：scoped fork 的借用存活已由 scope join 保证；`Scoped` 单独成检查义务（如跨 scope 持有检测）还是仅作文档能力？倾向先仅文档化，避免与规则 16（`view_escapes`）双报。
- **O3 服务面判定表 owner**：哪些服务属 shareable（现状文字 + `std/tasks_combinators_tests.blood` 隐含 Libc/Fs/Stdio）应成为编译器可查询的单一事实表（owner 放 `compiler/check/conc/` 还是 `std/tasks.blood` 注解）？待定，关系到是否新增服务注解语法。
- **O4 wasm lint 档位**：hard-reject 集是否包含"可阻塞但有出口"形态，须待 eval 测量（`AGENTS.md` Eval-gated DX）；本稿仅给框架不给终值。

## 8. 依赖

- 措辞受 C1（ADR 0002 约束谱系）结论影响（`docs/plans/iteration-01.md` C2 依赖顺序）。
- 捕获义务依赖 A1 存储闭包的捕获模型（`docs/specs/language-design-specs.md` 条目 1）；A1 未落地时范围裁剪见 §3.2。

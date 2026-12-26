# 语言设计规格条目

Status: draft

本文件把已识别的语言设计议题固化为规格条目。每条含四节：**背景/现状依据**（引用仓库实际文件）、**功能边界**、**输入输出契约**、**验收指标**。条目均为待实现需求；除非标注，状态为 *未实现*。Blood 处于 pre-alpha、零向后兼容阶段，落地时删除旧路径并在同一提交内清扫调用方与文档（见 `AGENTS.md`）。

---

## 1. 存储闭包第一类化（first-class capturing closures）

### 背景与现状依据
- `docs/guide/ownership.md` 规则 13：捕获闭包只能直接进调用（`T -> R`）；只有函数与其他闭包可作为 `fn(T) -> R` 存储（`unsupported:closure`、`second_class_closure`）。
- `docs/features/ownership-spec.md` 规则 15："A capturing closure can't be kept yet"——设计稿中闭包是一个由捕获内容组成的 struct，参数说明调用方式（`f`/`mut f`/`move f`）。
- `docs/guide/language.md`（Functions, failures, closures）：存储闭包 `fn(T) -> R` 不能捕获。
- 诊断现状见 `compiler/check/call_closure_infer_tests.blood`、`compiler/own/closure_capture_held_tests.blood` 等测试。

### 功能边界
- **阶段 A（线性单捕获）**：允许在局部、字段、enum payload、返回值中存储恰好一个捕获的闭包；闭包视为由捕获内容构成的普通值，遵循既有所有权规则（捕获为 `move` 时闭包拥有它，为借用时闭包是 holder，规则 3/13/14/16 原样适用）。
- **阶段 B（多捕获）**：允许多个捕获（异构捕获集合，内联结构，不隐式装箱）；捕获顺序与字段命名由编译器推导，用户语法不直接指定捕获集合。
- 不在范围：闭包到 `fn(T) -> R` 的隐式捕获擦除、动态分发、闭包相等性比较。

### 输入输出契约
- 输入：闭包字面量 `{ x => expr }`（可捕获局部），显式标注存储类型。新类型语法沿用 `docs/guide/language.md` 的效果子句顺序：`(T) -> R needs { S } fails { E }`（见条目 2）。
- 输出：通过 `compiler/own` 检查后，闭包值与任何其他值一样可 `move`/`clone`/`store`；调用点走既有 call 检查。
- 诊断：删除 `unsupported:closure` / `second_class_closure` 对合法形态的拒绝，改为仅对越界形态（阶段 A 中多捕获）报错。

### 验收指标
1. `compiler/own/` 与 `compiler/check/` 新增测试覆盖：单捕获闭包存入局部/字段/`Vec`/`enum` payload/返回值，且捕获借用与 `move` 两种形式都通过。
2. 借用捕获的闭包在 lender 死亡后使用报 `view_escapes`（规则 16 不变）。
3. `docs/features/ownership-spec.md` 规则 15 改为已实现描述，并保留拒绝样例。
4. 阶段 B 落地后，`docs/guide/ownership.md` 规则 13 重写；`blood guide ownership` 输出同步。

---

## 2. 闭包/函数类型携带 needs/fails 效果行

### 背景与现状依据
- `docs/guide/language.md`（Functions, failures, closures）：类型语法目前仅支持 `from { .. }` 与 `fails E` 子句——函数类型可带 `from` 与 `fails`，但 **`needs`（服务需求）未进入函数/闭包类型的语法**。
- `docs/guide/effects.md`（Signatures）：`fn f(x: T) -> U needs { S } fails { E }` 是函数级效果声明；效果行未对函数类型本身成体系。
- `docs/style.md` 第 1 节："The signature declares failure and effects"——`fails`/`needs` 承载效果是已锁定方向。

### 功能边界
- 函数与闭包类型可携带完整效果行：`(T) -> R needs { S1, S2 } fails { E }`；类型相等性比较逐子句比较。
- 高阶函数的参数与返回函数类型用效果行约束；效果不可虚报（与 `AGENTS.md` "never add undeclared needs on a trait impl" 同一原则）。
- 不在范围：效果多态（无 ``needs { S }`` 形式的类型变量）；trait 方法效果与 impl 效果的既有规则不变。

### 输入输出契约
- 输入：`fn twice<T>(g: (T) -> T needs { std.sys.Fs } fails { IoError }) -> T`。
- 输出：调用 `g(x)?` 时调用方必须处于 ``needs { std.sys.Fs }`` 作用域内且 `IoError` 可被 ``?``/`catch` 消费；未满足则诊断点名缺失服务或未处理失败（复用 `unhandled_failure`、`service_wiring` 系列语义）。
- 无效果子句的类型默认 `needs {}`、不可 `fail`；对含 `fails` 闭包存入无 `fails` 行的类型报类型不匹配。

### 验收指标
1. `compiler/check/` 测试：携带/不携带效果行的类型赋值、调用、存储全组合；效果行不等价即拒绝。
2. ``needs`` 不可满足时诊断引用具体缺失的服务名。
3. `docs/guide/language.md` 与 `docs/guide/effects.md` 的类型语法段落同步更新。

---

## 3. 可见性 flip 与 `@sealed`

### 背景与现状依据
- `docs/style.md`（Visibility，Planned 段，标注 *target, locked*）：裸顶层项与裸 struct 字段将变为私有（只保留 `pub`，移除 `priv`）；`@sealed` 用于密封 trait 与 service；同一 package 的子命名空间（`namespace p.worker`）获得对 `p` 私有项的 home 访问。
- 预留的迁移 pass：`compiler/rewrite/vis.blood` 已实现 `explicit-visibility` 与 `flip-visibility` 两个基于 parser-owned `Vis` 的可见性 pass。
- 现状行为见 `docs/guide/language.md`（Definitions & visibility）：裸项 "public for now"。

### 功能边界
- 本条目是可见性语义切换的规格：flip 后语言只接受 `pub`（导出）与隐式私有；`priv` 关键字从语法中移除，密封面由 `@sealed` 表达。
- `flip-visibility` pass 承担机械迁移：对既有代码补写 `pub`、剥离 `priv`、保留 pass 已声明的跳过项（如 ``@derive priv impl``）。
- 不在范围：跨 package 访问规则的新增放宽；`<pkg>.internal` 的 compiler 强制（见 `docs/style.md` `<pkg>.internal` 的 *target* 注记）。

### 输入输出契约
- 输入：仓库或工作区代码树（`blood rewrite --pass flip-visibility`）。
- 输出：语义等价的代码树——所有原 `pub` 项仍 `pub`；原 `priv` 项变为隐式私有；行为（检查、测试结果）不变。
- 切换日：编译器拒绝 `priv`（`old_syntax` 类诊断）；`@sealed` 拒绝非同 package 实现。

### 验收指标
1. `compiler/rewrite/pass_tests.blood`、`migration_tests.blood`、`surface_pass_tests.blood` 全绿，flip 后整仓 `blood check`/`blood test` 不变。
2. flip-visibility 对 pass 文档声明跳过的项零改动（diff 校验）。
3. 切换提交内完成：语法删除 `priv`、诊断更新、`docs/guide/language.md`、`docs/style.md` Visibility 段与 `AGENTS.md` 重写。

---

## 4. range/slice 模式补齐

### 背景与现状依据
- `docs/guide/language.md`（Pattern matching）明示："no range/slice patterns"。`match` 目前只支持变体/struct/通配模式，guards 只读。
- `docs/style.md`（Patterns and `catch`）规定 leading-dot、穷尽匹配等既有模式惯例，是新增模式形态的风格约束。

### 功能边界
- 新增：range 模式（如 `0..9`/`1..=n` 匹配整数标量）、slice 模式（如 `[x, ..rest]`、`[]`）。
- 范围模式要求编译期常量端点；slice 模式要求固定长度部分可静态判定或存在 `..rest` 吸收。
- 不在范围：非常量范围端点（用 guard 表达）、字符串内容的正则式模式。

### 输入输出契约
- 输入：`match n { 0..9 => .., _ => .. }`；`match xs { [] => .., [head, ..rest] => .. }`。
- 输出：`match` 穷尽性检查把 range/slice 纳入覆盖计算；不可覆盖时沿用现有非穷尽诊断。
- guard 仍只读（既有规则不变）。

### 验收指标
1. `compiler/syntax/` 解析测试 + `compiler/check/` 穷尽性测试覆盖：range 全覆盖（`0..9 | 10..=MAX` 类划分）与 slice 长度划分（`[]`/`[_, ..]`）。
2. 编辑器侧 `compiler/syntax/editor_drift_tests.blood` 同步。
3. `docs/guide/language.md` 删除 "no range/slice patterns" 句并给出语法。

---

## 5. 约束谱系统一：where 精化类型 → requires/ensures → pkg/verify

### 背景与现状依据
- `docs/guide/language.md`（Types & ownership）：``type Percent = u64 where self <= 100`` traps on violation，`Percent.check(n)` 返回 `Option`——精化类型现状。
- `docs/guide/language.md`（Functions）：``requires cond`` 与 ``ensures { r => cond }`` 为可选子句，属运行时契约。
- `README.md`（Easy to test）：模型检查走 [`pkg/verify/`](../../pkg/verify/) 库。
- 三者目前是三套独立机制，无统一的约束表达谱。

### 功能边界
- 统一目标：一条约束从轻到重可复用同一表达——
  1. `where` 精化类型（类型级、构造/赋值时检查、违规 trap）；
  2. `requires`/`ensures`（函数级运行时契约，fail-closed）；
  3. `pkg/verify` 模型检查（全可达状态空间验证，测试期）。
- 统一的谓词语言（纯、只读、可由 `pkg/verify` 消费）是共同底座；三层只是检查时机不同。
- 不在范围：SMT 全证明器；`ensures` 的编译期证明。

### 输入输出契约
- 输入：同一谓词表达式在三处的使用（如 `self <= 100`）。
- 输出：`where` 处违规 trap；`requires` 处违规按 `fails` 报告（不可静默）；`pkg/verify` 处违规成为失败的反例输出（shrunk）。
- 谓词必须无副作用、无 `needs` 调用（与 `catch` guard 纯度规则一致）。

### 验收指标
1. 同一谓词函数在三层各有一条通过测试与一条失败测试。
2. `compiler/check/contracts/`（现有目录）承载统一谓词解析；`compiler/prove/` 与 `pkg/verify` 消费同一表示。
3. `docs/guide/language.md` 增补"约束谱"总述，三层互链。

---

## 6. 错误模型收敛：fails 规范轨 / Result 存储轨

### 背景与现状依据
- `docs/style.md`（Errors）："Raise `fails { Error }`; use `Result<T, E>` for stored outcomes or returning an unconsumed `move item: T`（`try_send`）"——双轨分工已是规范，但两轨间的转换面散落在 ``?``/`??`/`try` 语义里。
- `docs/guide/effects.md`（Failures）：``?`` 在 `Result<T, E>` 上返回 `.Err(e)`，否则 raise；`try { .. }` 把一种错误类型转成 `Result<T, E>`——即两轨互转现状。
- `AGENTS.md`（Zero unsafe）：`Result` 只用于存储结果或归还未消费的 `move` 输入。

### 功能边界
- 规范轨：`fails { E }` + `fail`/``?``/`??`/`catch`——传播与处理的一等路径。
- 存储轨：`Result<T, E>`——仅用于存储结果值或归还未消费的 `move` 输入；不新增"用 Result 做控制流"的 API。
- 收敛目标：两轨转换只有两个命名形态——入轨 `try { .. }`（raise → Result），出轨 ``?``（Result → raise，须同 E）；消除第三种转换路径。
- 不在范围：改 `Option` 语义；改 `main` 退出码规则。

### 输入输出契约
- 输入：任意含 `fail`/``?`` 的函数体。
- 输出：`fails` 函数的错误到达 `main` 打印 `blood failure:` 并退出 1（现状保持）；`Result` 存储后无隐性自动 raise。
- lint：对只被 ``?`` 立即消费的 `Result` 中间值给出 advice（回归规范轨），按 `docs/style.md` 第 7 节 gating 语义。

### 验收指标
1. `compiler/check/catch_e2e_tests.blood`、`fail_operand_tests.blood`、`fails_tests.blood` 覆盖双轨全部转换形态。
2. 全仓扫描确认无绕过两轨的第三种转换（如自造 ``.Err`` 构造逃逸）。
3. `docs/guide/effects.md` 增补"两轨"总述段。

---

## 7. Shareable/Portable 语言级发送性契约

### 背景与现状依据
- `docs/guide/concurrency.md`（Parallel CPU work）：worker 只能触达 `shareable` services 与状态（`Mutex`、`Atomic`）；（Channels 段）`Channel<T>` 要求 `T: ?Discard + std.Portable`。
- `docs/style.md`（Thread-pinning）：线程钉扎类型（neither `Portable` nor `Shareable`）当前内嵌 `priv _pin: std.Pinned`；*(target)* 裸 `@thread_pinned` 属性（废弃 `std.Pinned`）。
- 发送性判定目前靠类型标记组合约定，无编译器层面的统一发送性检查条目。

### 功能边界
- 语言级契约：`Portable`（值可跨边界按字节表示转移）与 `Shareable`（可被多线程并发持有）成为编译器检查的正式能力。
- 检查点：`fork`/`par_map`/`Channel.send`/`Shared.new` 等越界点，值必须满足对应约束，否则诊断点名缺失的 trait。
- 不在范围：放宽 `std` vouching 机制（`docs/style.md` Lookup and sealing 段）。

### 输入输出契约
- 输入：含非 `Portable`/`Shareable` 值越界点的代码。
- 输出：编译期拒绝，诊断指明越界点、值类型、缺失 trait 与建议（`.clone()`、`Mutex`/`Atomic` 包装、或 `@thread_pinned` 说明）。
- `@thread_pinned`（*target*）落地后 `std.Pinned` 移除（seed bump 前不删，见 `docs/style.md` 注记）。

### 验收指标
1. `compiler/own/`/`compiler/check/` 测试覆盖三类越界点（fork、Channel、Shared）各拒绝与通过样例。
2. `docs/guide/concurrency.md` 链接本规格。
3. `@thread_pinned` 迁移后全仓无 `std.Pinned` 残留。

---

## 8. wasm 阻塞语义编译期拒绝或警告

### 背景与现状依据
- `docs/guide/concurrency.md`：wasm 上任务轮流执行；`Channel.recv` 若需要更晚的任务则永不返回（即便在 `with_timeout` 内），`recv_timeout` 立即给 `Timeout`；`sleep` 可以阻塞。
- `README.md`：Blood 编译到 native 与 WebAssembly；wasm 构建依赖 `wasm-ld`；`docs/targets.md` 列 `--target` 值。
- 现状：死锁语义只在 guide 中文字描述，无编译期检查条目。

### 功能边界
- 当编译目标为 wasm32 时，对依赖其他任务推进才可能完成的调用（如无界 `Channel.recv`、等待式 `wait_any`）在**编译期**给出诊断：默认拒绝（hard-reject）或按"测得的 eval 摩擦 vs 编译成本"选择 warn-and-normalize（决策依据 `AGENTS.md` Eval-gated DX）。
- `recv_timeout` 等立即返回形态不触发诊断。
- 不在范围：改 wasm 运行时调度模型。

### 输入输出契约
- 输入：`--target wasm32`（或等价 target 值，见 `docs/targets.md`）+ 含阻塞调用的代码。
- 输出：编译期诊断，指明调用点、阻塞原因、替代 API（`recv_timeout` 等）；native 目标不受影响。
- 诊断代码进入 `compiler/lint/`（`RULE_META` 为规则码唯一 owner，见 `docs/style.md` 第 7 节）。

### 验收指标
1. `blood test` 用例：同一文件在 native 下零诊断、wasm 目标下出诊断。
2. 若选 warn-and-normalize，需附 agent eval 测量记录（`AGENTS.md` Eval-gated DX）。
3. `docs/guide/concurrency.md` wasm 段链接本规格。

---

## 9. comptime 确定性求值指纹与缓存契约

### 背景与现状依据
- `compiler/comptime/` 目录现仅含 `nondet.blood` 与 `nondet_tests.blood`——非确定性检测已存在，说明 comptime 求值以确定性为前提，但求值结果指纹与缓存契约无成文规格。
- 缓存红线（`AGENTS.md` Canonical caches only / `docs/invariants.md`）：编译器缓存必须复用 `Stage<R>`、`compiler/store_v2/` 或既有 pruned cache；禁止 bespoke cache。`compiler/bir/digest.blood`、`layout_hash.blood` 是既有摘要 owner。
- `compiler/eval/` 目录承载常量求值（`interp*.blood`、`consts.blood`、`budget_tests.blood`）。

### 功能边界
- comptime 求值输入（规范化 AST + 求值环境指纹）→ 确定性结果 → 摘要指纹 → 复用 `Stage<R>`/`store_v2` 存储。
- 确定性前提：同一指纹必须产出按位相同的求值结果；`comptime/nondet` 检出的非确定来源不得进入指纹命中。
- 指纹变更（编译器版本、语义规则变化）必须失效旧缓存而不是误命中（`AGENTS.md`：仅在旧本地缓存会误读字节时 bump on-disk header）。
- 不在范围：新建独立缓存目录（违反 canonical caches 红线）。

### 输入输出契约
- 输入：comptime 表达式与求值预算（`compiler/eval/budget_tests.blood` 所示预算机制）。
- 输出：求值结果 + 指纹；缓存命中要求指纹相等且非确定检测通过。
- 失效：指纹不匹配即重算，绝不复用。

### 验收指标
1. 缓存命中/失效测试：同一输入二次编译命中；微改语义后失效重算。
2. 非确定（`comptime/nondet`）来源的求值不进缓存（测试证明）。
3. 摘要计算只经既有 digest owner（`compiler/bir/digest.blood` 或 `docs/invariants.md` 指定的 store owner），无 `std.hash.Blake3.derive_key` 裸调用——lint `cache_keys` 通过。

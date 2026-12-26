# 设计稿 A1+A2：存储闭包（线性单捕获）与闭包效果行

- **状态：** draft，评审后才立项代码改动（`docs/plans/iteration-01.md` 里程碑 1）。
- **上游结论：** `docs/research/adr-0001-closure-firstclass.md` 倾向方案 A（线性单捕获），本文是 ADR 要求的「编译器侧设计稿」。
- **覆盖条目：** `docs/plans/iteration-01.md` A1（存储闭包）与 A2（闭包效果行）；A2 依赖 A1 的捕获模型，合稿推进。

## 1. 目标与非目标

### 目标

1. **可存储、可捕获**：闭包捕获至多一个 `move` 所有权值后，可存进字段、`Vec<T>`、返回值并择机调用——突破 `docs/guide/ownership.md` 规则 13 的 `unsupported:closure` / `second_class_closure` 拒绝。
2. **线性消费语义**：存储闭包是 `linear` 值（与 `std.os.Fd`、`Task<T, E>` 同类，`docs/guide/ownership.md` §Linear types）：调用即恰好消费一次，无消费路径须显式释放或交给 `?Discard` 容器。
3. **效果行闭环**（A2）：闭包类型携带 `needs` / `fails` 声明，与调用点推断（`compiler/check/call/closure.blood`、`compiler/check/call_closure_infer_tests.blood`）统一；`provide` 装配收集闭包 `needs` 并入调用方。
4. **零隐藏引用计数**：环境按 `move` 转移，不引入原子计数（`docs/guide/ownership.md` §Zero-RC buffers）；不引入 lifetime 语法（`docs/guide/ownership.md` 开头）。

### 非目标

1. **多捕获**：不支持捕获列表（`move a, clone b, view c` 同时入一个闭包）；捕获至多一个值，且必须 `move`。多捕获是方案 B 的口径，ADR-0001 已裁决本迭代不扩（若借捕获需求真实出现另开 ADR）。
2. **逃逸到跨 task 的共享闭包**：存储闭包不实现发送性标记，禁止 `fork` / `std.sys.Waker` 等跨任务捕获发送；发送性统一由 C2（发送性契约草案）另行覆盖。
3. 不改现有三种 callable 的语义：`A -> B`（借回调）与 `fn(T) -> R`（不捕获代码指针）保持现状（`docs/guide/language.md` §Functions, failures, closures、`docs/style.md` §1 Callables）。
4. 不引入 `_exn` / `io_` 式后缀（`docs/style.md` §1 原则 3）。

## 2. 语法草案

### 2.1 存储闭包类型写法

现有闭包字面量解析在 `compiler/syntax/parse_closure_tests.blood`（`|a: T, mut b, move c: U| -> R { b }`，binder 模式已有 View/Mut/Move 三态），现有类型子句位是 `from { .. }` then `fails E`（`docs/guide/language.md`）。新增**存储闭包类型**写法：

```blood
closure(T) -> R from { cap } needs { S } fails { E }
```

- `closure` 为类型关键字，参数表与返回类型照旧；右结合同 `A -> B`。
- `from { cap }` 声明捕获项：类型级只写捕获**槽位类型** `cap`（至多一个；省略 `from` 即无捕获，等价纯代码指针的另一种拼写，允许但 `fn(T) -> R` 仍是规范写法）。
- `needs { S }` / `fails { E }` 为 A2 效果行，可选，省略时推断规则见 §7。
- 子句顺序固定：`from` → `needs` → `fails`，与函数签名 `-> U needs { S } fails { E }` 的顺序一致（`docs/guide/language.md` §Functions）。
完整示例（存回调 + 择机调用）：

```blood
struct Retrier {
    step: closure() -> u64 from { Clock } needs { std.sys.Clock } fails { TooBig },
}
```

### 2.2 捕获语法（字面量）

闭包字面量在现有 `|..|` 形式上新增捕获前缀，只允许出现零或一个捕获项：

```blood
// move 捕获：环境所有权进入闭包对象（唯一允许的捕获方式）
let c: closure(Vec<u64>) -> u64 = move v |items| { items.len() }

// 不捕获：与现状一致，可直接作为 fn(T) -> R 存储
let f: fn(u64) -> u64 = |n| { n + 1 }

// 借回调现状（A -> B）：只能进调用，不能存储，不变
xs.filter { x => x.ok }
```

### 2.3 正反例（6+ 例）

**正例 1：存进字段，择机调用（核心场景）**

```blood
struct Timer {
    on_tick: closure(u64) -> () from { Log } needs { std.sys.Log } fails { TickError },
}

fn make(logger: std.sys.Log) -> Timer needs { std.sys.Log } {
    Timer { on_tick: move logger |n| { std.sys.Log.line("tick $n") } }
}

fn fire(t: Timer, n: u64) -> () fails { TickError } {
    move t.on_tick(n)   // 调用即消费该闭包值
}
```

**正例 2：`Vec` 中的回调表，逐个 `move` 消费**

```blood
let steps: Vec<closure() -> u64 from { Config }> = Vec.new_linear()
steps.push_linear(move cfg || { cfg.port() })
let first: u64 = steps.drain_with(move steps) { move step => step() } ?? 0
```

**正例 3：返回存储闭包（环境随闭包转移）**

```blood
fn counter(base: u64) -> closure() -> u64 from { base } {
    move base || { base + 1 }
}
let c = counter(41)
assert move c() == 42   // 调用点消费
```

**正例 4：效果行 + `?` 传播**

```blood
let load: closure(str) -> Row from { Db } needs { std.db.Db } fails { DbError } =
    move db |key| { std.db.Db.get_row(db, key)? }
let row = move load("a")?   // 调用点的 fails 必须覆盖 DbError
```

**正例 5：`?Discard` 交互——存不消费就用 discard 容器**

```blood
// storage closures satisfy ?Discard; pooled cleanups drop them
let pool: Vec<closure() -> () from { Fd }> = Vec.new_linear()
pool.push_linear(move fd || { std.os.Fd.close_quiet(move fd) })
```

**正例 6：`defer` 释放路径**

```blood
fn run_once(step: closure() -> () from { Sess }) -> () {
    defer discard(step)          // 提前 return 时由 defer 兜底释放（§3.2）
    move step()
}
```

**负例 1：多捕获（非目标 1）→ 拒绝**

```blood
// REJECTED second_class_closure_multiple_captures:
let bad = move a, move b || { a + b }        // 至多一个捕获
let bad2 = move v |xs| { let y = w; xs.len() }  // 隐式第二个捕获同样拒绝
```

**负例 2：借用捕获（方案 B 口径，本迭代不做）→ 拒绝**

```blood
// REJECTED second_class_closure_view_capture: borrow-captured storage closures are not in scope
let bad: closure() -> u64 from { view T } = |x| { x.n }
```

**负例 3：调用两次（非线性）→ 拒绝**

```blood
let c = counter(0)
// REJECTED linear_not_consumed / closure_consumed_twice:
let a = c()
let b = c()   // c 已在第一次调用被消费
```

**负例 4：不消费就丢弃 → 拒绝**

```blood
// REJECTED linear_not_consumed:
fn f() { let c = counter(0) }   // 无调用、无 defer 释放、非 ?Discard 容器
```

**负例 5：存储借回调 `A -> B`（现状不变）→ 拒绝**

```blood
// REJECTED second_class_closure (保留此诊断给本形态):
let f: Vec<A -> B> = Vec.new()   // 借回调不能存储；要么 clone 环境写存储闭包，要么改 fn(T) -> R
```

**负例 6：跨 task 发送存储闭包（非目标 2）→ 拒绝**

```blood
// REJECTED closure_not_shareable:
fork { let c = counter(0); move c() }   // 存储闭包不跨 fork 边界（C2 统一裁决发送性）
```

**负例 7：效果行未覆盖 → 拒绝**

```blood
// REJECTED unhandled_failure:
fn g() { let load = move db |k| { db.get_row(k)? }; move load("x") }  // g 缺 fails { DbError }
```

## 3. 类型规则

### 3.1 线性（单次调用）

- `closure(T) -> R ..` 声明为 `linear`（同 `std.os.Fd` / `Task<T, E>`，`docs/guide/ownership.md` §Linear types）：`move` 传参、`move x.field` 抽字段后原位置为空（规则 2 的 `use_after_move` 语义沿用），调用是唯一的**消耗**路径。
- 调用语法 `move c(args)`：`c` 必须 `move` 进入调用（与 `Shared.release_with(move x)`、`Vec.drain_with(move v)` 的动词一致）。非 `move` 调用按现有 `moved_read_param` 拒绝。
- 因此 `closure` 类型不在 `<T>` 的隐式 `Discard` 内，须走 `?Discard`（`docs/guide/language.md` §Generics & traits：plain `<T>` requires `Discard`, `?Discard` accepts linear values）。

### 3.2 释放语义

- **类比 `Shared.release_with`**：`Shared<T>` 的 `new`/`release` 与 `release_with(move x) { move v => .. }` 是「消耗点即释放点」的先例；存储闭包把消耗点（调用）定为释放点，闭包环境（那个单一 `move cap`）在调用体内释放。仿照 `release_with` 提供标准释放动词 `discard(c)`（实现落 `std.mem` 或 std 既有 owner，评审时定名），语义为不经调用直接释放环境。
- **类比 `Task.join`**：`Task<T, E>` linear 释放靠 `join`；闭包的「join」就是调用本身。`defer discard(c)` / `errdefer`（`docs/guide/effects.md` §defer and errdefer）覆盖「构造后提前 return」路径；`defer` 反序 unwind 语义直接复用。
- **`?Discard` 交互**：满足 `?Discard` 的容器族（`Vec.new_linear<T>()`、`push_linear`/`pop_linear`、`Vec.drain_with(move v) { move x => .. }`，`docs/guide/ownership.md` §Linear types）对存储闭包全部生效：`push_linear` 存入、`drain_with` 逐个 `move` 消费是回调表的正解（正例 2/5）。`Option<linear T>` 的既有规则（`if x is .Some(v)` borrows unless `move x`）同样适用于 `Option<closure ..>`。
- 环境为 `linear` 值（如闭包捕获一个 `Fd`）时，释放闭包等价释放该环境：`discard(c)` 把释放义务转给捕获值的 `defer`/释放路径，不产生新机制。

## 4. 检查器规则

### 4.1 捕获项的 origins 约束

类比规则 9（returned view carries sources' origins，`view_escapes`）与规则 13 的现有拒绝：

- 捕获项必须是**可 `move` 的 owner 值**：local、`move` 参数或其解构结果。view/loan 不能捕获——`view_escapes` 的「locals cannot escape」在捕获点上同样成立；捕获一个借值等价于贷款逃逸进闭包对象，直接拒绝（负例 2，诊断 `second_class_closure_view_capture`）。
- 捕获后在构造点，被捕获 local 按 `move` 语义失效（规则 2），构造表达式整体携带该值的 origins 上限；捕获 `from { cap }` 写进类型后，checker 无需跨语句追踪贷款（这正是选方案 A 的理由：没有「闭包持有贷款」这种新 Holder 形态）。
- 捕获项不得是 `Shared<T>`/`Channel` 等可发送 linear 的别名借用；捕获这些类型本身允许（所有权转移），跨 task 发送仍由非目标 2 拒绝。

### 4.2 `second_class_closure` 诊断的新形态

`second_class_closure`（现拒绝一切「捕获闭包进存储位置」，证据：`compiler/check/call_closure_infer_tests.blood:911`、`compiler/own/param_storage_escape_tests.blood` 多处）**保留但收窄**，退役分两步：

- 阶段一起停发于「单 `move` 捕获的存储闭包」新写法；旧形态继续由它拒绝：存储位置里的借回调 `A -> B`（负例 5）。
- 新增专属诊断，替代原先混在 `second_class_closure` 里的拒绝：
  - `second_class_closure_multiple_captures`：字面量捕获项 > 1（负例 1）；
  - `second_class_closure_view_capture`：捕获项是 view/loan（负例 2）；
  - `closure_consumed_twice`：linear 消费两次（复用/并列 `linear_not_consumed` 的措辞风格，`docs/guide/ownership.md` §Linear types）；
  - `closure_not_shareable`：跨 `fork` 发送（负例 6）。
- 阶段三按 ADR-0001 的零后向兼容条款一次性删除 `second_class_closure` 本体与其测试断言（sweep `compiler/check/`、`compiler/own/`、`compiler/drive/skill_drift_tests.blood`、`docs/`）。

## 5. `needs` 效果行：provide 装配闭环

- 闭包类型的 `needs { S }` 是**类型的一部分**：把带 `needs` 的闭包存进字段即把服务依赖带进该类型；函数签名持有该字段不自动获得 `S`——调用（消耗）闭包的那条语句才需要 `S`。
- **root 收集**：`provide { L } { .. }` 的装配器（现状见 `docs/guide/effects.md` §Services and provide）在 root 处收集体内出现的存储闭包字面量的 `needs`，并入该 root 的隐式可提供集合——与「`main` leaves what it provides itself out of its `needs`」同一条装配规则，无需新通道。
- **调用方传播**：非 root 函数调用（消耗）一个 `closure .. needs { S }` 值时，把 `S` 并入自身 `needs`；漏写即 `unhandled_failure` 同族的 `missing_provider` / `service_wiring` 报法（`docs/guide/effects.md` §Diagnostic codes）。类型进字段不触发传播，只有调用点触发——保持 verdict 局部。
- **层内一致性**：闭包字面量体内 `std.sys.*` 等 authority 调用沿现有 `needs` 推断；字面量显式 `needs` 与体内推断取并集，多余声明不报（`needs` 声明放宽，`fails` 仍须精确，见 §7）。

## 6. 迁移计划（三阶段，ADR-0001 结论）

### 阶段一：语言核

- `compiler/syntax/`：闭包字面量增加捕获前缀（`move v |..|`）；类型侧新增 `closure(..)` 类型节点（参照 `compiler/syntax/parse_type_tests.blood` 的类型解析与 `compiler/syntax/nodes.blood` / `ast.blood` 的类型表示）。解析回归全仓库跑（`AGENTS.md`：parser changes on the full repo）。
- `compiler/check/`：`call_closure_*` 推断路径接入存储闭包（`compiler/check/call/closure.blood`）；新诊断 `second_class_closure_multiple_captures` / `second_class_closure_view_capture` / `closure_consumed_twice` / `closure_not_shareable`。
- `compiler/own/`：捕获点的 origins 约束（§4.1），落点参考现有 `callback_return_loan_tests.blood` / `param_storage_escape_tests.blood` 覆盖面。
- std 收敛点：`std.mem.discard`（或评审定名）+ `Vec` 族确认 `new_linear`/`push_linear`/`drain_with` 对 `closure` 生效即可，不新增容器 API（「One canonical thing」）。
- 回归影响面：`second_class_closure` 断言的既有测试（`compiler/check/call_closure_infer_tests.blood:911-912`、`compiler/own/param_storage_escape_tests.blood`、`compiler/check/cap_sandbox_tests.blood` 等 grep 命中处）需按新形态改写；`compiler/drive/skill_drift_tests.blood` 与 `blood-dev check-examples`（诊断代码属 taught form）。

### 阶段二：stdlib 迁移

- 以 `Vec.drain_with` 为模板逐个评估 sink API（`docs/guide/ownership.md` §Linear types 列表）改接存储闭包的通用形式；沿 clone ladder 词汇与「The verb predicts ownership」（`docs/style.md`）命名。
- 回归影响面：改一个 API 同步改调用方与文档示例（`docs/` in-code `///`），同一 commit；`blood-dev check-examples` 全量。

### 阶段三：退役

- 一次性删除 `second_class_closure` 与被替代的旧 sink API（预 alpha 零后向兼容，`AGENTS.md`）；sweep `compiler/check/`、`compiler/own/`、文档与 `docs/guide/*`。
- 退役前实测 verdict 时间（`blood check` / `blood test` 增量路径）不破秒级目标（`AGENTS.md` "Measure first"、ADR-0001 权衡表）。

每阶段落地时按 `AGENTS.md` "Eval-gated DX" 跑 agent evals 测量新 callable 光谱（四写法并存）的教学摩擦，hard-reject vs. warn-and-normalize 以实测为准。

## 7. 测试计划（新增 `*_tests.blood` 用例清单）

命名沿用现有风格：`test "英文句子"`（见 `compiler/check/call_closure_infer_tests.blood:23`、`compiler/syntax/parse_closure_tests.blood:11`）。建议新增：

1. `compiler/syntax/parse_closure_tests.blood` 增例：`test "stored closure type parses from, needs and fails clauses in order"` —— `closure(T) -> R from { cap } needs { S } fails { E }` 逐子句 span 断言。
2. 同文件：`test "capture prefix parses as a single move binder before the parameter list"` —— `move v |items| { .. }` 的捕获项与参数表分离。
3. `compiler/own/stored_closure_capture_tests.blood`（新文件）：`test "a single move capture leaves the captured local empty at the construction site"` —— 规则 2 的 `use_after_move`。
4. 同文件：`test "a view capture into a stored closure is refused second_class_closure_view_capture"`（负例 2）。
5. 同文件：`test "two capture items are refused second_class_closure_multiple_captures"`（负例 1）。
6. 同文件：`test "a stored closure returned from a fn keeps its environment with it"`（正例 3 的 origins 版本：返回闭包不借任何调用方 loan）。
7. `compiler/check/call_stored_closure_tests.blood`（新文件）：`test "calling a stored closure twice is refused closure_consumed_twice"`（负例 3）。
8. 同文件：`test "a stored closure consumed by call frees the environment and checks clean"`（正例 1 的消费路径）。
9. 同文件：`test "a non-move call on a stored closure is refused moved_read_param"`。
10. 同文件：`test "an unconsumed stored closure in a linear position is refused linear_not_consumed"`（负例 4）。
11. `compiler/check/stored_closure_effects_tests.blood`（新文件，A2）：`test "a stored closure needs clause joins the caller needs only at the call site"`（§5 调用方传播）。
12. 同文件：`test "provide at a root collects the needs of stored closure literals in its body"`（§5 root 收集；对照 `docs/guide/effects.md` 的 provide 测试写法）。
13. 同文件：`test "a fails row missing the closure error is refused unhandled_failure"`（负例 7）。
14. `compiler/own/stored_closure_discard_tests.blood`（新文件）：`test "defer discard releases a stored closure on early return"`（正例 6）。
15. 同文件：`test "Vec push_linear and drain_with accept stored closures as ?Discard"`（正例 5）。
16. 同文件：`test "forking with a stored closure in scope is refused closure_not_shareable"`（负例 6）。

其中 4/5/7/10/13/16 为负例（断言诊断码与 site），3/6/8/9/11/12/14/15 为正例；全部沿用「snippet 留在字符串字面量内」的既有做法（`compiler/check/call_closure_infer_tests.blood` 文件头注释）。

## 8. 开放问题（待用户裁决）

1. **类型关键字定名**：`closure(T) -> R` 是否采用？备选：`stored(T) -> R`、`cap(T) -> R`、复用 `fn` 并以捕获子句区分（`fn(T) -> R from { cap }`）。关键字进 `compiler/syntax/` 词表，属 taught form，须过 eval 门禁。
2. **释放动词定名与归属**：`discard(c)` 放 `std.mem`（与 `take`/`replace` 同处）还是新增 `std.closure.discard`？`Shared.release_with` 是否顺带获得 `closure` 重载以统一「消耗即释放」词汇？
3. **`from { .. }` 子句是否必填**：无捕获存储闭包写 `closure(T) -> R`（省略）还是强制写 `from {}`？省略更顺，但与 `fn(T) -> R` 的边界变模糊（正例 1 用了省略式零捕获）。
4. **`needs` 的严格度**：闭包类型显式 `needs` 是否要求与体内推断**精确相等**（如 `fails`），还是并集放宽（§5 当前取放宽）？放宽减少摩擦，精确匹配让字段类型自文档化更诚实。
5. **旧借回调诊断的过渡文案**：阶段一至三之间，`second_class_closure`（负例 5 形态）的错误信息是否改写为「迁移提示」（指向存储闭包写法），ADR-0001 阶段一提到「改发迁移提示」——确认是否随本迭代实现，或推迟到阶段三统一删。
6. **捕获 linear 环境的 `discard` 义务**：闭包捕获 `Fd` 等 linear 值时，`discard(c)` 是转发其释放路径（§3.2 当前设计）还是要求捕获值本身 `?Discard`？影响 std 收敛点。
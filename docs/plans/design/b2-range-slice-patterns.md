# B2 设计稿：range 模式与有限 slice 模式

Status: draft（设计稿阶段，不改代码）
Spec 来源: docs/specs/language-design-specs.md 条目 4（range/slice 模式补齐）
Iteration: docs/plans/iteration-01.md B2

## 1. 现状与依据（可溯源）

- `docs/guide/language.md` §Pattern matching 明文："no range/slice patterns"；`match` 穷尽、guards 只读、`Row { a, .. }` 跳过剩余。
- `docs/guide/language.md` §Loops：`for i in 0..n` 与 `1..=n` 已是范围字面量语法（半开与 `..=` 闭区间两种），range 模式与其对齐。
- `docs/style.md` §Patterns and `catch`：leading-dot 变体模式、穷尽匹配、join `|` 等惯例是新增模式形态的风格边界。
- 解析/检查器现状：
  - `compiler/check/const_pattern_tests.blood`：常量模式已存在（整型字面量可作 match arm），range 模式是它的自然延伸。
  - `compiler/check/pattern/`（`decide.blood`、`guard.blood`、`match/`、`refutable.blood`、`shape.blood`、`useful.blood`）：模式 refutable/irrefutable 分类、shape 计算、usefulness/穷尽性判断的 owner 目录。
  - `compiler/check/pattern_guard_tests.blood`、`pattern_bare_tests.blood`：守卫与裸模式的既有行为基线。
  - `compiler/check/match_scale_tests.blood`：大规模 match 的既有性能基线，穷尽性算法需保持规模表现。

## 2. range 模式

### 2.1 语法草案

match arm / `is` 右侧模式位置允许：

```blood
match n {
    0..9 => "under nine",      // 半开：0 <= n < 9
    9..=100 => "nine to hundred",
    _ => "other",
}
```

与 `is` 兼容（join `|` 组合沿用既有惯例）：

```blood
if n is 1..=100 | 200..=299 { .. }
k is .A | .B | 0..=9
```

端点规则：
- 两端均为**编译期常量标量**（整型 `u8..u64` / `i8..i64`）。`f32`/`f64` 不做 range 模式：浮点无相邻步进语义，范围判断用 guard 表达。
- 端点可以是命名常量绑定（常量/const fn 结果），不是任意运行时表达式；非常量端点拒绝，诊断指向 guard 替代写法。
- `a..b` 要求 `a < b`；`a..=b` 要求 `a <= b`；编译期可判违反即拒绝（`inverted_range`）。
- 空区间 `5..5` 编译期拒绝（永不匹配，属 `unreachable_pattern` 特例来源，`empty_range`）。

### 2.2 与现有语法的相容性

- `for i in 0..n` 已用 `..`/`..=`；模式侧沿用同一记号，无新关键字、无 `in` 附加语法（本稿不采纳 `n in 1..=100 =>` 形式：arm 本身就是" scrutinee 对该模式成立"的谓词，重复写 `n in` 冗余，与 `match` 既有"模式直接描述 scrutinee"惯例不符）。
- leading-dot 变体模式不受影响：`.Some(1..=9)` 允许在 payload 内嵌 range 模式。
- 元组模式：`match (a, b) { (1..=9, 10..=99) => .. }` 允许。
- `is` 不取元组的既有规则不变（`docs/guide/language.md` §Pattern matching）。

### 2.3 正反例

正例：

1. `match n { 0..9 => .., 9..=MAX => .. }` —— 两臂对 `u64` 全覆盖，无需 `_`。
2. `if x is 1..=100 { .. }` —— `is` 上使用。
3. `.Some(n) if n is 1..=9 => ..` —— guard 内 `is` range（守卫仍只读）。
4. `match c { .Code(0x20..=0x7e) => .., .Code(_) => .. }` —— enum payload 内嵌。
5. `match n { -128..=0 => .., 1..=127 => .. }` —— `i8` 全覆盖闭区间划分。
6. `(0..=9 | 20..=29) => ..` —— 同臂 join 多段 range。
7. `match n { 1.. => "positive", ..0 => "negative", _ => "zero" }` —— 开放端（若采纳，见 O1）。

反例（编译期拒绝）：

- R1 `match n { lo..10 => .. }` —— 端点为运行时绑定名：拒绝 `non_const_range_bound`。
- R2 `match x { 0.0..1.0 => .. }` —— 浮点 range：拒绝 `float_range_pattern`。
- R3 `match n { 10..=1 => .. }` —— 端点反序：拒绝 `inverted_range`。
- R4 `match n { 5..5 => .., _ => .. }` —— 空区间：拒绝 `empty_range`。
- R5 `let 1..=9 = x;`（无 else 的 irrefutable 位）—— 拒绝 `refutable_pattern`（既有诊断）；`let 1..=9 = x else { return }` 合法。
- R6 `match s { "a".."z" => .. }` —— 字符串 range：拒绝 `non_scalar_range`。
- R7 `1..=9 if x = 1 => ..` —— 守卫内赋值：沿用 `invalid_pattern_guard`（守卫只读，规则不变）。

## 3. 有限 slice 模式

### 3.1 语法草案

```blood
match xs {
    [] => "empty",
    [a] => "one",
    [a, b, ..rest] => "two or more, rest borrows",
}
```

- 固定前缀元素 + 至多一个尾部 `..rest`；本稿不含中段 `..`（`[a, .., b]`，见 O2）。
- `rest` 绑定为**借用视图**（`view [T]` 位），不移动、不拥有：slice 模式只在借用的 slice/`Vec`/数组上做，元素绑定默认读借用；需要拥有时在 arm 体内显式 `.clone()`（affine/`move` 既有规则，`docs/guide/language.md` §Types & ownership）。
- `for x in move xs` 的消费式遍历不因此改变；slice 模式绝不隐式 move 容器。
- 匹配对象类型：`[T; N]`、借用位的 `[T]` 与 `Vec<T>`。对 `[T; N]`，固定前缀长度 > N 或 `[]` 对非零长数组可编译期判死 arm。
- 非 `Copy` 元素：绑定是读借用（`view T` 位），对元素调用需要 `move` 的 API 拒绝（`view_escapes` 家族；与 `docs/specs/language-design-specs.md` 条目 1 验收指标 2 同源纪律）。

### 3.2 穷尽性交互

- **range 模式不产生无条件穷尽性**：range 是区间谓词，穷尽性检查把它并入"整型全域的区间覆盖计算"，与常量 arm 合并；只有当区间并集证明 = 类型全域（或存在 `_`/开放端）才算穷尽。因此"加了 range 也不会让本可穷尽的 match 变不可穷尽，也不会替 slice 补上 else"。
- **slice 模式需 else（或写满划分）**：`[a, ..rest]` 覆盖"长度 >= 1"，`[]` 覆盖长度 0——对 slice/`Vec` 二者合并才穷尽；只写 slice 模式不写满长度划分时必须存在 `_`（或 arm else），否则沿用现有非穷尽诊断（`compiler/check/pattern/decide.blood` 判定入口），不新增语义。
- 覆盖计算只在长度维度做点集（`len == k`）+ 射线（`len >= k`），复杂度与 `match_scale_tests.blood` 基线同阶。

## 4. 守卫交互（不变式）

- 守卫仍只读：`invalid_pattern_guard` 规则原样适用（与 `compiler/check/pattern/guard.blood` 同一纪律：无赋值、突变、move、`defer`、`fail`、`needs`；同 ADR 0002 纯读谓词子语言约束）。
- range/slice 不放宽守卫纯度；`[a, ..rest] if rest.len() > 0` 合法（纯读）。

## 5. 检查器与 BIR 影响点

- `compiler/syntax/`：模式 AST 增 `Range`（两端 Option 常量）与 `Slice`（前缀 + Option rest）两个节点；`compiler/syntax/editor_drift_tests.blood` 同步（spec 条目 4 验收指标 2）。
- `compiler/check/pattern/shape.blood`：range → 标量类型区间 shape；slice → 长度 shape。
- `compiler/check/pattern/useful.blood` / `decide.blood`：usefulness 判定从"逐点常量"扩为"区间求交"，交为空即死 arm。
- `compiler/check/pattern/refutable.blood`：range/slice 在 irrefutable 位置判 refutable。
- `compiler/bir/`（`bir.blood`、`operands.blood`）：range arm 降为两比较分支；slice 固定前缀降为长度检查 + 逐元素比较，`..rest` 降为借用视图构造。目标：**零新 BIR opcode**，仅 lowering 规则；`bir_verify_tests.blood` 兜底。
- 诊断名草案（owner 见 `docs/style.md` §7 `RULE_META`）：`non_const_range_bound`、`float_range_pattern`、`inverted_range`、`empty_range`、`non_scalar_range`、`slice_move_bind`（对 slice 绑定做 move 的提示指向 `.clone()`）。

## 6. 迁移步骤

1. 语法：`compiler/syntax/` 解析 range/slice 模式（match/is 位置；let-else 放行 refutable 判定）。
2. shape/usefulness：`compiler/check/pattern/` 扩区间覆盖与长度覆盖。
3. lowering：BIR lowering 规则 + `bir_verify_tests.blood`。
4. 文档：`docs/guide/language.md` 删除 "no range/slice patterns" 句并给出新语法段；`docs/style.md` §Patterns 补惯例（推荐以 `_` 收尾）。
5. `blood-dev check-examples` 与 `compiler/drive/skill_drift_tests.blood`（taught form）。

## 7. 测试计划（>=8）

1. `compiler/check/range_pattern_tests.blood`：半开/闭区间各命中 + 落空各一条。
2. 同文件：整数全域 range 划分无 `_` 即穷尽（正例 1、5）；缺一段报非穷尽。
3. `compiler/check/range_pattern_const_tests.blood`：命名常量端点通过；运行时绑定端点报 `non_const_range_bound`。
4. 反例四件：float / inverted / empty / 字符串 range 各一（诊断文本断言）。
5. `compiler/check/slice_pattern_tests.blood`：`[]` / `[a]` / `[a, b, ..rest]` 三分长度划分穷尽；`Vec<T>` 与 `[T; N]` 各一组。
6. 同文件：slice 元素绑定是借用——对非 `Copy` 元素调用 move API 报 `view_escapes` 家族诊断。
7. 守卫交互：`..rest` 绑定进 guard 纯读合法；guard 内突变拒绝（`invalid_pattern_guard`）。
8. 嵌套：`.Some(1..=9)`、元组内 range、struct payload 内 slice 各一通过样例。
9. 穷尽性规模：仿 `match_scale_tests.blood` 造 200+ range 臂，编译时间不回退（性能基线）。
10. 编辑器侧：`compiler/syntax/editor_drift_tests.blood` 补 range/slice 模式样例。

## 8. 开放问题（>=3）

- **O1 开放端语法**：`1..` / `..0` 是否纳入？若纳入，`..`（全开）等价 `_`。倾向纳入（与 `for` 范围记号同形），但语法面更小的替代是"只 `_` 收尾"。待评审裁决。
- **O2 中段与多重 `..`**：`[a, .., b]` 是否进入本迭代？覆盖计算需长度区间而非前缀射线，成本高一档。建议迭代一不做，留 spec 后续条目。
- **O3 range 与 `std.Ord`**：`docs/guide/language.md` §Generics & traits 规定 `< <= > >=` 走 `std.Ord`，但模式匹配发生在类型检查早期。建议 range 模式限内建整型、不走 `Ord`（浮点与用户 `Ord` 类型均排除）；待评审确认。
- **O4 `let` 位置的 slice 解构**：`let [a, ..rest] = xs else { return }` 是否允许对 `Vec` 直接使用（`rest` 借用期与 lender 存活交互，规则 16）？建议允许且借用期不超过 lender。

## 9. 依赖

无前置依赖（`docs/plans/iteration-01.md` B2）。实现里程碑中排第一（见同文件"里程碑"节）。

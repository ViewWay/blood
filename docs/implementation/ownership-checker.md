# ownership-checker — 基于 origins 摘要的所有权检查器

## 模块位置与管线

- 目录：`compiler/own/`（所有权检查主体）、`compiler/cfg/`（CFG）、`compiler/prove/`、`compiler/bir/`（BIR 验证）。见 `compiler/README.md` 管线表："Ownership, CFG & BIR verification"。
- 行为规范：`docs/features/ownership-spec.md` 定义 16 条规则；其中规则 1–14、16 已实现，**规则 15 是尚未实现的设计**（spec 原文："rule 15 is a design that isn't"）。
- 回归示例：`docs/features/examples/ownership-spec/`（24 个程序，含有意被拒样例，由 `docs/package.blood` 的 `unloaded` 字段登记，含通配 `*/*refus*`）。

## 核心算法（origins 摘要）

1. **按函数生成摘要**：对每个函数，检查器推断其结果可能指向哪些 place（origins）以及它可能修改哪些 place。签名可用 `-> view str from { a, b }` 显式设定 origins 上限。
2. **调用方对摘要检查**：调用处按摘要核对借用/移动/互斥；正文改动可能使调用方失败。
3. **同轮重检**：`ownership-spec.md` 明确"an edit to a body can make a caller fail, and the caller is rechecked in the same run"——这是增量正确性的关键：不能只缓存函数自身事实，必须沿调用边失效。

## 关键接口/形状

- 参数三态：`x: T` 读借用、`mut x: T` 独占借用、`move x: T` 转移所有权；调用点显式重复（点接收者的 `mut` 自动）。
- 借用梯队：view → move 进单调用 sink → `.to_owned()`/`.to_vec()` → `.clone()`（`docs/guide/ownership.md` "Clone ladder"）。
- 线性类型：`Shared`/`std.os.Fd`/`Task` 等 `linear` 一次性释放；`?Discard` 界定可弃性（`Vec.new_linear`/`push_linear`）。

## 踩坑记录（仓库可查证）

- **闭包不可存储**：捕获闭包只能直传；存储闭包 `fn(T) -> R` 不可捕获（规则 13，诊断 `unsupported:closure`/`second_class_closure`）。绕行形状：sink 回调（`Vec.drain_with(move v)`）。
- **非 place 的 `mut` 实参**：v0.0.23 起，`?`/`??`/`try`/`if`/`match`/循环等表达式作为 `mut` 实参被拒（`invalid_inout_argument`，releases/v0.0.23.md），需先绑定 `let x = g()? 。
- **live view 阻写**：`rows[i].n = ..` 原地写，`let r = rows[i]` 产生 view（`live_view`）；从元素只能 Copy 出来不能 move（`move_from_index`）。
- **回归测试入口**：`blood test compiler/own/strict_tests.blood`（compiler/README.md "Quick check"）。

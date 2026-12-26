# 第一轮复盘 — 2026-12-26

撰写日期：2026-12-26（Asia/Karachi 时区当天）。本轮工作：通读仓库文档（`AGENTS.md`、`README.md`、`docs/style.md`、`releases/v0.0.23.md`、`docs/guide/upgrading.md`、`docs/guide/language.md`、`docs/guide/ownership.md`），产出语言设计建议与规划文档（`docs/plans/`、`docs/retrospectives/`）。

## 本轮成果：语言设计建议 9 条（全部可溯源）

1. **存储闭包（线性单捕获）。** 现状：捕获闭包只能直接进调用，可存储的 `fn(T) -> R` 不能捕获（`docs/guide/ownership.md` 规则 13：`unsupported:closure`、`second_class_closure`；`docs/style.md` §1 "Callables"）。建议：允许至多一个线性捕获的存储闭包。→ 已立项为 `docs/plans/iteration-01.md` A1。
2. **闭包效果行。** 签名必须声明失败与效果（`docs/style.md` §1 原则 3：`fails` 与 `needs`），但闭包字面量没有逐效果行的声明形式。建议：闭包类型行上携带 `needs`/`fails`。→ iteration-01 A2。
3. **`@sealed` 密封语义。** `docs/style.md` §2 Visibility "Planned *(target, locked)*" 已锁定 sealed traits and services；需先给出精确语义并裁决其与开放 service（`layer` 可替换）的冲突。→ iteration-01 B1。
4. **range/slice 模式。** `docs/guide/language.md` §Pattern matching 明确 "no range/slice patterns"，与 `for` 循环已支持的 `0..n`/`1..=n` 不对称。建议补齐。→ iteration-01 B2。
5. **约束谱系 ADR。** `requires`/`ensures` 是运行时契约（`docs/blood-defaults.md`；`docs/guide/language.md` §Functions），`where` 细化类型是编译期 trap（同文件 §Types）；两类约束的产生/消费/诊断归属缺一份 ADR。→ iteration-01 C1。
6. **发送性契约统一文档。** `Portable`/`Shareable`/`Scoped` 与 *(target)* `@thread_pinned`（`docs/style.md` §1 "Thread-pinning"）分散在多处；`releases/v0.0.23.md` 的 `objc.SendableRetained` `!Shareable` 调整说明契约边界需要统一成文。→ iteration-01 C2。
7. **视图命名收敛到 *(target)*。** `docs/style.md` §4 "Lookup, absence" 已锁定移除 `_view`/`_cloned`/`_opt`、`get` 返回 `Option<view T>`、补 `require`；本轮确认这是后续迭代的候选迁移项。
8. **分词返回值 *(target)* 收敛。** `docs/style.md` §4 "Mutation" 已锁定 `sorted()`/`trimmed()` 等分词形式；建议在存储闭包落地后一并评估，避免重复迁移成本。
9. **`capacity()` 更名与 `Duration` 进 `@prelude`。** 均为 `docs/style.md` 已锁定的 *(target)*（§4 "Ranges and capacities"、§4 "Duration and units"）；建议纳入同一批 `blood rewrite` 迁移 pass 规划，与 `docs/guide/upgrading.md` §4 的 pass 机制对齐。

## 遗留问题

- **仓库无独立 `ROADMAP.md`。** 愿景只能从 `README.md`（"seconds from edit to complete verdict"）、`AGENTS.md`（Goal 行）与 `docs/style.md` Planned 段推导；规划以 `docs/plans/` 承载，是否需要顶层 ROADMAP 由用户裁决。
- **所有设计条目均未获用户确认。** 本轮 9 条建议与 `docs/plans/iteration-01.md` 的六个条目（A1/A2/B1/B2/C1/C2）都处于设计稿/草案状态，评审通过前不进入实现。
- **`flip-visibility` 启用计划缺位。** pass 已在编译器预留（`compiler/rewrite/pass.blood`、`compiler/rewrite/vis.blood`）且在 `docs/guide/upgrading.md` §4 标注 disabled；启用方案必须等 B1 `@sealed` 裁决后立项。

## 风险清单

- **闭包第一类化与现有 sink API 迁移成本。** 现有 sink 约定（`docs/style.md` §6 "Sinks and cursors"、`docs/guide/ownership.md` 规则 13 与 Clone ladder）以 `move` 进调用为主；允许存储捕获后需重新审视 `MoveCapture` 类拒绝与回调构建 DSL（`docs/style.md` §6 "Build DSLs"：body 不得进嵌套闭包，避免 `LoopMoveCapture`/`BlockExpand`）。
- **`@sealed` 与 "service 是开放接口" 的语义冲突需先裁决。** `docs/style.md` §3 "Service layer names" 的 `layer` 模式默认可替换/可叠加；`@sealed` 若作用于 `service`，必须先定义 layer 边界，否则与 Planned 段自身的 service 用法冲突。
- **错误模型三分叉增加诊断复杂度。** 包级 `Error` / `Owner.Error` / 次级 `FooError`（`docs/style.md` §3 "Errors"）叠加 `fails`/`?`/`catch`/`??`（`docs/guide/language.md` §Functions）与 planned 的 `struct Error` 统一 *(target)*，闭包效果行（A2）会进一步放大诊断面；C1 的谱系 ADR 需覆盖诊断归属。
- **wasm 阻塞语义跨目标不一致。** 原生与 WebAssembly 目标的并发/阻塞行为分叉（`docs/targets.md` 承载 target 矩阵；`pkg/ui/web` 为独立包，`README.md`）；C2 发送性契约草案需明确 wasm 目标下 `fork`/阻塞原语的边界，避免契约在两个目标间语义漂移。

## 后续动作

- 按 `docs/plans/iteration-01.md` 里程碑顺序：设计稿齐备 → 用户评审 → 实现立项。
- 用户确认后再创建任何实现类任务；本目录与 `docs/plans/` 仅承载文档。

## 第 2 轮补记（同日，蜂群设计稿阶段）

按 `docs/plans/iteration-01.md` 的设计稿里程碑，产出 4 份设计稿（`docs/plans/design/`，共 816 行，未改任何代码）：

- `a1-a2-stored-closures.md`：存储闭包（线性单捕获）+ 效果行；16 测试用例、6 开放问题。
- `b1-sealed.md`：`@sealed` 推荐模型 A（同 workspace layer 可写、外部锁定包不可）；11 测试用例、5 开放问题。
- `b2-range-slice-patterns.md`：range 复用 `..`/`..=`、slice 只借用；10 测试用例、4 开放问题。
- `c2-sendness.md`：Shareable/Portable/Scoped 升格 + wasm 三档；显式依赖 A1 捕获模型。

校验：8 个被引用仓库路径全部存在；`blood` CLI 本机不可用，evidence 基线维持待执行。新遗留问题：约 19 条开放问题待用户裁决（closure 6、sealed 5、patterns 4、sendness 4）；A1→C2 存在设计依赖链，评审应按 A1 → C2 → 其余顺序进行。

## 第 4 轮补记（同日，进入实现阶段）

- 更正第 2 轮“工具链不可用”为误判（PATH 缺 `~/.blood/bin`），第 3 轮已解锁并跑通基线。
- A1 全切片经实现调研确认跨 10 子系统不可单票完成（硬点：Move 捕获在 `x_merge_closure_cap` 缺失、own linear memo 无内建 TyNode 接入、meta 变体级联 15+ 文件），已按 5 步拆分记入 `docs/plans/iteration-01.md`。
- **第 1 步语法层切片已落地并通过全部门禁**（lead 独立复核）：10 文件 +67/-3 + 9 条新测试；新诊断 3 个（`stored_closure_type_unsupported` / `stored_closure_capture_unsupported` / `stored_closure_effects_unsupported`），fail-closed、拒绝而非猜测。证据见 `docs/evidence/evidence-log.md` EV-08~13。未 commit。
- 模型路由说明：本部署子代理仅 glm-5.3-flash 档可用（无 5.4 路由）。

## 第 5 轮补记（同日，B1 切片落地）

- A1 第 2 步确认外部硬阻塞（seed ty_node stub 布局锁定），已 blocked 并固化可复用设计结论；改道 B1。
- B1 @sealed 切片经两次零 diff 撤回（第一次发现跨包可见性需 seal 进接口面；第二次产出 6 步落点地图）后第三次落地：marker wire + def/sig 字段 + 属性解析 + `sealed_impl` enforcement，门禁全绿（EV-14~19，lead 复核）。service `sealed_layer` fail-closed TODO。
- 过程经验：撤回不是失败——三票产出的落点地图（sig stem 共享 def 字节、coherence 是唯一真包身份挂点、marker 先例样式）使第三票一次成功；跨包负例的 harness 是 `cap_sandbox_tests.blood` 的 `sf_k2_code` fixture。

## 第 6 轮补记（同日，B2 range 模式落地）

- B2 首票零 diff 撤回，产出关键调研：`PatNode.Range/Slice` 表示层在 std.meta 已存在（无 seed 约束），闸门仅两处显式拒绝 + check 决策树。lead 裁决：端点限整数字面量双端，命名常量/开放端等 meta 端点 Const/Option 化（同批等 release）。
- 第二票落地 A 半（range）：syntax/resolve/check 三层 + 12 条测试（含真实 VM 执行与穷尽性负例），门禁全绿（EV-20~26，lead 复核）；顺带清了 A1 的 editor highlight 欠账（closure 关键字进 6 个编辑器定义文件）。
- 累计代码改动：31 文件 +477/-41，新测试文件 3 个，std/ 零触碰，未 commit。实现顺序经验：每票先调研出「表示层是否已存在」再动手，可提前避开 seed 墙。

## 第 7 轮补记（同日，slice 绿子集）

- B2 B 半按预授权以『已绿子集』交付：parse/resolve 完整落地（SliceRest 三态，修复 at_punct token 位 bug），check 闸门改专用 `slice_pattern_checker_pending` 诊断（含临时变通指引：len() + range arms 或 len==k 守卫）。check 决策树为唯一剩余面，len 原语/元素绑定/rest 视图实现地图已由代理备好。
- 门禁全绿（EV-27~31，lead 复核，find 全目录 154/154 级联回归）。累计 31 文件 +531/-40，新测试文件 4 个。
- 纪律沉淀：『已绿子集 + 精确剩余面 + 下票地图』优于半绿或硬撤回——pending 诊断本身就是对用户的诚实边界（AGENTS.md honest boundaries）。

## 第 8 轮补记（同日，slice check 决策树落地）

- slice check 两票撤回各产出关键架构事实：①pat_scope/pat_leaf 强制 binder 走 slot place，rest=xs[k..len] 视图无 cfg.Step 子切片步是真架构缺口（非临时可绕）；②PatTrail 加 origin 字段使元素索引 val 在 pat_walk 期创建并支配全部叶，slots 无需 decide 期重写。第三票按裁决以 prefix-only 范围落地，门禁全绿（EV-32~35）。
- 穷尽性零新代码：slice 臂归一化为 Ctor.Int 点 + shape 归一化（Slice→IntSpan{0,MAX}、Array→IntSpan{N,N}），pat_span_gap 现有扫掠直接生效——设计稿 §3.2 预言的机制与实现完全吻合。
- lead 裁决记录：拒绝『..rest 绑整段重切片』的语义不诚实变通；数组列 Open→IntSpan 改动经全量 pattern/find 回归验证零翻转。
- 累计：33 文件 +667/-45，4 个新测试文件（39 条新测试），std/ 零触碰，未 commit。

## 第 9 轮补记（同日，元素值子模式与根因级修复）

- 本轮经历三次定性修正（own/flow cap → 决策树 Budget → 最终 trace 锁定 pat_prefix 缺 VStep.Index 臂），最终一行修复解决 decide 无限循环；教训：受控实验的归因要等「候选点逐一加探针证伪」完成才能写进证据链。
- 元素值子模式通用化正式落地（pat_walk_cols 笛卡尔合并，Bind/Wildcard 限定移除），22/22 全绿（EV-36~39）。
- VM 侧遗留三条 repro（非 u64 比较 lowering、同位置多值测试臂、嵌套元素类型传递，均 invalid_bir at run）已实测记录，link 侧全 accepted——是 emit/bir 面的独立票。
- 累计：35 文件 +715/-59，4 个新测试文件（46 条新测试），std/ 零触碰，未 commit。

## 第 10 轮补记（同日，VM 面三连结果）

- 按修一条绿一条纪律交付：嵌套 slice FIXED（`pat_slice_fixed` 手搓 elem_place 替换外层 path 丢外层 Index 步；改 pat_place 追加，一行）；i64/variant 单臂归因修正（本就正确，上轮 repro 是双臂形状——repro 质量直接影响归因）；双值测试臂 PENDING（计划期 Const 被树期 dispatch 块覆盖，VerifyRule 11，跨 decide/builder，设计说明固化）。
- slice_pattern_tests 31/31（EV-40~43 lead 复核全绿）。
- 教训沉淀：上轮『三条 repro』中两条的失败形状与归因不符——负例 repro 必须在最小化时同时核对失败形状，否则定位会沿错误面展开。
- 累计：36 文件 +717/-60，4 个新测试文件（55 条新测试），std/ 零触碰，未 commit。


## 第 3 轮补记（同日，工具链解锁与 evidence 基线）

关键发现：`blood 0.0.23` 早已安装于 `~/.blood/toolchains/v0.0.23`，此前误判“工具链不可用”仅因 PATH 未含 `~/.blood/bin`。本轮执行了真实基线并回填 `docs/evidence/evidence-log.md`：

- 通过：EV-01 check、EV-02 lint（exit 0，427 advice 非阻塞）、EV-04 kaizen --strict、EV-05a strict 52/52、EV-05 示例 3/3（被拒清单保持卸载）、EV-06 own 全量 1274/1274。
- 环境性波动：EV-07 skill 漂移 22/23，失败项 native 复跑通过（沙箱缓存重定向所致），如实记录未改写预期。
- 未完成：EV-03 棘轮被 dev 分支既有的 `pkg/abi/export_tests/live_export_tests.blood:26` derive_attr 拒绝阻断（本会话仅改 docs/，非本次引入）。
- 新风险登记：`~/.cache/blood` 不可写导致缓存降级到 /tmp，影响增量复用与个别测试引擎；如长期在本沙箱内跑测试，建议放行该目录。

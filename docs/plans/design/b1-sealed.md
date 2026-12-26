# Design: `@sealed` for traits and services (b1-sealed)

Status: draft (design only; no code in this document is implemented).
Language: 简体中文正文，代码与标识符保留英文。

本文稿为 [`docs/style.md`](../../style.md) Visibility 段 Planned (target, locked) 中
"`@sealed` for sealed traits and services" 的落地设计。目标文件:`docs/plans/design/b1-sealed.md`。

## 1. 目标与非目标

### 目标

1. 给 `trait` 与 `service` 声明引入显式 `@sealed` 属性, 使作者可以声明"该接口不承诺对开放扩展"。
   服务于 [`docs/style.md`](../../style.md#visibility) 的 private-by-default flip:
   flip 之后裸接口(无 `pub`)将不可见, `@sealed` 是作者在 flip 前标记"未来封闭"的迁移锚点。
2. 定义 `@sealed trait` 的语义: 外部包不能再新增 `impl`。
3. 定义 `@sealed service` 的语义: 外部包不能再新增 `layer` 并 `provide`。
4. 统一诊断命名, 接入现有 `blood.Code`/`sealed_field_*` 家族与 `RULE_META` 层面的可查性。
5. 与 `flip-visibility` 一次性切换的先后顺序达成裁决并写明前置条件。

### 非目标

1. 不实现 private-by-default 本体(裸 item 翻转)——那是 `flip-visibility` 的一次性切换。
2. 不改变 `priv` 字段/变体/操作现有的 sealing 行为(`compiler/check/expr/aggregate.blood` 的
   `agg_read_sealed`/`agg_build_sealed`、`sealed_field_read`/`sealed_field_write` 保持原样)。
3. 不引入对 `struct`/`enum` 的 `@sealed`(其封闭性已由 `priv` 字段/变体 + 现有检查承担)。
4. 不改变 effects 体系本身: `needs`/`provide`/`bundle` 语法与 [`docs/guide/effects.md`](../guide/effects.md)
   中其余规则不动, 只在其上收紧"谁能写 layer"。
5. 不提供 per-op 粒度的开放/封闭混排(如 `@sealed(op = ...)` 白名单式属性参数)。

## 2. 现状核实记录

以下每条均核实于本仓库当前工作树(2026-12-26 读取)。

### 2.1 `docs/style.md` Planned 原文

`docs/style.md` "### Visibility" 段(行 58-62), 原文引用:

> - **Planned *(target, locked)*:** bare top-level items and bare struct fields become private (`pub` only, drop `priv`), with `@sealed` for sealed traits and services; mark true `pub` exports here first, then flip in one release. Same-package child namespaces (`namespace p.worker`) will gain home access to `p`'s private items and fields while staying isolated from siblings (`p.cache`) and outside packages.

> - **Lookup and sealing** (details in [`language.md`](../skills/blood/references/language.md#visibility)): one owner per qualified name per package; `pub` names are globally unique. ...

即: `@sealed` 是 locked 方向, 作用于 sealed traits 与 services, 与 private-by-default flip 绑定在同一 release 计划中。

### 2.2 `flip-visibility` 的预留位置与禁用方式

- **Pass 定义与排除:** `compiler/rewrite/pass.blood` 行 27-35 的 `pub enum Pass` 含 `FlipVisibility`;
  `PASSES` 表(行 37-45)登记了 `"flip-visibility"`; `Pass.all()`(行 63-70)与 `Pass.names()`(行 72-81)
  均显式跳过 `.FlipVisibility`, 因此它不出现在 `--list` 输出中。
  `compiler/rewrite/pass_tests.blood` 行 46 断言 `Pass.all().len() == 6 && !Pass.all().contains(.FlipVisibility)`。
- **Pass 本体已实现:** `compiler/rewrite/pass.blood` 行 99 `.FlipVisibility => rewrite_visibility(text, tree, .Flip)`;
  `compiler/rewrite/vis.blood` 实现了 `VisMode.Flip`: 裸 item 加 `pub`(行 144), 删除显式 `priv` 标记
  (行 145 走 `push_priv_delete`)。`vis.blood` 头注释(行 1-12)明确它是
  "a one-shot, non-idempotent cutover pass", 且 `trait`/`service`/`layer`/`impl` 成员与枚举变体
  "left untouched"——即 flip 不会自动翻内部成员, 这是 §4 顺序论证的一部分证据。
- **CLI 禁用与 exit 2:** `compiler/drive/cli/rewrite.blood` 行 18:
  `priv const FLIP_VISIBILITY_DISABLED: str = "pass `flip-visibility` is disabled until the private-by-default cutover"`;
  行 866-868 与行 896-898: 当显式 `--pass flip-visibility` 或 `--to` 计划包含该 pass 时,
  `return rewrite_error("usage", FLIP_VISIBILITY_DISABLED, fmt, 2)`。
  `compiler/drive/cli_parse.blood` 行 1130-1134 在解析阶段同样拦截并给出
  `FLIP_VISIBILITY_DISABLED` 提示; 行 1395 的 caution 文案注明 "flip-visibility is reserved for the one-shot private-by-default cutover and is disabled until the flip"。
- **文档侧:** [`docs/guide/upgrading.md`](../guide/upgrading.md) §4 (行 61):
  "**`flip-visibility` is disabled:** reserved non-idempotent private-by-default cutover; omitted from `--list`, refused (exit 2)."
  [`releases/v0.0.23.md`](../../../releases/v0.0.23.md) Highlights 行 11:
  "(`flip-visibility` is reserved for a future cutover; do not run it yet.)"。
  同文案镜像于 `compiler/drive/guide_data.blood` 行 1177。
- **Migration 侧预留:** `compiler/rewrite/migration_tests.blood` 行 133-135 表明 `.Pass { name: "flip-visibility", from_before: "0.0.24" }` 可解析但会在运行期被上述 CLI 拦截; `compiler/drive/rewrite_tests.blood` 行 749-758 断言它在 `.Pass`、`RULES.blood` 与 `--to` 三条路径上都保持 refused (exit 2)。

### 2.3 现有 sealing 机制(与本设计相邻, 不改动)

- 诊断码已存在于 `compiler/ir/codes.blood`(`SealedFieldWrite` 行 21, `SealedFieldRead` 行 97),
  snake_case 名 `sealed_field_write`/`sealed_field_read`。
- 检查核心在 `compiler/check/expr/aggregate.blood`(`agg_read_sealed` 行 339、`agg_build_sealed` 行 390、
  `agg_field_sealed` 行 398): `priv` 字段的读取按包规则、构建/写按 namespace 规则封死;
  `priv` 变体与 `priv` trait/service 操作同理(见 `compiler/check/call_tests.blood` 行 34-81:
  跨 namespace UFCS 调用 `priv` trait op 报 `sealed_field_write`)。
- service 的封闭雏形已存在: `compiler/check/thread_spawn_tests.blood` 行 119 的用例标题
  "sealed pub service with priv default op returning priv struct blocks external call and override while inheriting default"
  —— 今天"密封"服务的方式是给 op/字段标 `priv`, 但 service 本身作为接口仍是开放的(见 2.4)。
- `@sealed` 语法尚未存在: 对全仓 `.blood` 文件 grep `@sealed` 无任何匹配; style.md 的 Planned 段是唯一的规范出处。

### 2.4 已知张力: "A service is an open interface" vs `@sealed`

[`docs/guide/effects.md`](../guide/effects.md) "Services and provide" 段原文:

> - A service is an open interface, for pure code too: a library asks with `needs { S }`, and any package can write a `layer`.

这与 style.md Planned 的 "`@sealed` for sealed traits and services" 直接冲突: 前者说 service 默认任何包都能写 layer,
后者要允许作者声明 service 封闭。本设计的核心裁决(§4)即回答: `@sealed` 之后"open"收缩到什么范围。
原则: 默认规则不变(service 保持 open), `@sealed` 是作者显式的 opt-in 收缩, 这与 `effects.md` 现文可共存——
只需把该句改写为 "A service is an open interface unless marked `@sealed`"。

## 3. `@sealed` 语义草案

### 3.1 语法

```blood
@sealed trait Ord2 { .. }        // 外部包不可新增 impl
@sealed service Clock { .. }     // 外部包不可新增 layer 并 provide
```

- `@sealed` 只接受 `trait` 与 `service` 顶层声明; 用于其他 item 产诊断 `sealed_wrong_owner`(见 §5)。
- 与 `pub` 正交: `@sealed pub trait T` 合法(公开接口但封闭扩展); flip 之后裸 `@sealed trait T` 同样合法
  (包内可见)。`@sealed` 不改变名字查找/可见性, 只改变"谁可以实现"。
- 属性实现走解析器现有 attribute 通道(`blood.Surface` item attributes), 不新增语法关键字, 与
  style.md "*(target: compiler-enforced by package/manifest identity, no new keyword, ...)*" 的
  `<pkg>.internal` 同路数。

### 3.2 `@sealed trait` 的含义

- `impl T for X` 只有当 `impl` 所在文件的 package identity 等于 trait 声明 package 时才合法;
  其余包新增 impl 报 `sealed_impl`。
- trait 的默认方法/约束能力不变: 使用侧 `T -> T`、`needs` 等不受影响。
- 这与 `std` 已有的"封闭能力"惯例一致(如 cap sandbox 测试中 `std.rt.*`/`@intrinsic` sealed outside
  std/compiler, 见 `compiler/check/cap_sandbox_tests.blood` 行 164), 只是把它变成可声明的作者意图。

### 3.3 `@sealed service` 的含义与关键裁决: 与开放 layer 的关系

现状: `layer L: S` + `provide { L }` 是任何包都可用(`effects.md`: "any package can write a `layer"`)。`@sealed` 需要裁决这个开放性收缩到哪。三个候选模型:

**模型 A — 同 workspace 内 layer 仍可写, 外部已发布包不可:**

- 判定单位: package identity 是否来自同一 workspace(`workspace.blood` 同根)。同 workspace 的 app/test
  可为 `@sealed` service 写 `layer` 并 `provide`; 依赖图上外部 fetched 包(含发布后的本包历史版本)不行。
- 优点: 保留本地组合自由(测试替身、app 专属层不必回到声 明包), 实现代价最小——现有
  `blood.PkgMeta`/workspace 发现机制已能区分 root 包与外部包(`compiler/drive/session/prepare_readonly.blood`
  已按 workspace 布局组织 sealed checkout)。
- 缺点: "sealed"边界随 workspace 变化, `std` 这类被所有 workspace 消费的包收益打折(std 自己的
  `@sealed` service 对每个消费方 workspace 都等于同 workspace?否——std 是 fetched 锁定包, 属外部,
  语义自洽, 但需要文档讲清"同 workspace"不等于"同 namespace")。

**模型 B — 显式 `@open layer` 白名单:**

- trait/service 声明处写 `@sealed(open: [Vault.Adapter, ...])`, 只有列出的全限定 layer 名可实现在外部包。
- 优点: 最精确, 声明方完全掌控扩展面, 与 `pkg/vault` cap-sandbox 测试(行 1477-1505)期望的
  "指定 adapter 放行、其余拒绝"的形态天然对齐。
- 缺点: 白名单是全局唯一 `pub` 名单, 更新它是 breaking-ish 行为; 与 style.md "one canonical thing" 与
  "Name only the difference" 的精神偏重; 且在 flip 之前引入属性参数会扩大 flip 当天的语法迁移面;
  `@sealed` 属性带参数也打破本仓库属性大多为裸标记或 `key: value` 简单形态的惯例。

**模型 C — sealed 完全禁止 layer:**

- `@sealed service S` 后, 只有 `S` 声明包(及其声明的 default layer)可用; 外部连测试都不能 provide 替身。
- 优点: 语义最强、最易实现、解释成本最低。
- 缺点: 直接切断测试替身与 `provide` 流程, 与 `effects.md` "tests write `provide`" 的既有工作流冲突;
  `std.sys` 的 16 个服务全部声明 default layer 且被测试大量替换(`provide { std.sys.Clock.Fixed }`),
  `std` 若采用则自伤; 强迫所有测试层进声明包, 违反"extend the owner"在测试场景的现实成本。

**推荐: 模型 A, 附一条折衷。** 理由:

1. 它保住 `provide`/测试替身这条 `effects.md` 已确立的工作流(排除 C 的最大代价);
2. 它不需要新语法面(排除 B 的白名单参数), 与 `@sealed` 作为裸属性迁移成本最小的目标一致;
3. "同 workspace 可写"恰好对应今天 cap-sandbox 中已有的信任轴(package identity/trust), 实现可复用
   `blood.PkgMeta` 与 home-package 判定, 不引入新判定器;
4. 需要精确放行个别外部 adapter 的少数场景(如 `vault.Adapter` 模式), 可由声 明包自己
   `pub fn` 工厂或退一步在后续版本叠加模型 B 的 `@open layer` 作为第二阶段, 不阻塞 b1。

折衷记录: 模型 A 下 `std` 作为外部锁定包对消费方关闭, `std` 自己的测试层放在 `std` 包内
(`std.sys.Clock.Test` 等本就由 std 提供, 与现状一致), 因此不产生实际迁移痛苦。

### 3.4 与现有 `priv` op sealing 的关系

`@sealed` 封的是"接口的扩展面"(impl/layer), `priv` 封的是"成员的访问面"(op/字段)。两者叠加:
`@sealed service` + `priv` default op 正是今天 `compiler/check/thread_spawn_tests.blood` 行 119
用例的行为的显式化版本。

## 4. 与 visibility flip 的先后顺序论证

裁决: **`@sealed` 语法与检查先于 `flip-visibility` 启用, 且必须如此。** 论据:

1. **flip 是非幂等一次性 pass, 不可逆运行。** `vis.blood` 行 11-12 与 `pass.blood` 行 24-25 明确
   "one-shot, non-idempotent"。flip 当天所有裸 item 变 `pub`, `priv` 标记被删除。若作者想在 flip 后
   才补 `@sealed`, 语法必须已存在且检查器已稳定——否则 flip 产出的代码树引用了一个当时还不存在的
   属性, 无法回退重跑。
2. **flip 不触碰 trait/service 内部成员。** `vis.blood` 行 8-9: "`trait`/`service`/`extern`/`layer`/`impl`
   members ... are also left untouched"。这意味着 flip 当天无法为作者自动推导哪些 service 应封闭;
   `@sealed` 标注必须由作者在 flip 前显式完成, flip 只处理 item/字段层面。先有 `@sealed`,
   作者才有一个可以在 flip 前增量落地的标记动作。
3. **迁移 pass 的互斥闸门顺序。** `explicit-visibility`(已启用)先给裸 item 加 `pub`; flip 再删 `priv`。
   `@sealed` 作为属性不参与这两个 pass 的 span 编辑, 但 `flip-visibility` 的启用前置条件应当包含
   "检查器已认识 `@sealed`", 否则 flip 当天标记了 `@sealed` 的代码会因未知属性而 parse/挂失败。
   (现状: 属性解析对未知属性已有行为, 见 style.md 行 21 `@budget(max_steps = ...)` 被拒为
   `old_syntax` 的先例——未知属性不会静默通过。)
4. **发布管线已有挂点。** `releases/v0.0.23.md` 行 11 与 `upgrading.md` §4 已把 flip 定为
   "reserved for a future cutover"; `compiler/drive/rewrite_tests.blood` 行 758 展示了
   `to-0.0.24.blood` Migration 里 `from_before: "0.0.24"` 的桥接预留。`@sealed` 的启用版本落在
   flip 版本之前(`from_before` 语义), 让 `blood rewrite --to` 在 flip 版本上先跑 `@sealed` 检查
   再执行 flip pass 成为同一管线内的顺序约束。

## 5. 查错规则与诊断名草案

沿用 `compiler/ir/codes.blood` 的 UpperCamel 枚举 + snake_case 名风格(与 `SealedFieldWrite` ->
`sealed_field_write` 一致), 并登记进 `blood.Code` 与 `RULE_META` 同源映射(`compiler/derive/ir_tests.blood`
行 61 已示范 name 映射的测试形态):

| 诊断名 | 触发 | 修法提示要点 |
|---|---|---|
| `sealed_impl` | 外部包对 `@sealed trait` 新增 `impl` | 在 trait 声明包内实现, 或联系声 明方放行 |
| `sealed_layer` | 外部包对 `@sealed service` 新增 `layer` 并在 `provide` 使用 | 用声明包提供的层, 或把层放回同 workspace |
| `sealed_wrong_owner` | `@sealed` 用于 `trait`/`service` 以外的 item | 移除属性; struct/enum 的封闭由 `priv` 承担 |
| `sealed_open_conflict` | `@sealed service` 与 `@open layer`(未来模型 B)白名单外的 layer 冲突(预留) | — |

- 消息渲染接 `compiler/diag/render/human.blood` 的 guide topic 映射:
  `sealed_impl`/`sealed_layer` 映射 "traps"(与 `.SealedFieldRead | .SealedFieldWrite` 行 1559 同组);
  `sealed_wrong_owner` 映射 "language"。
- 复用 `agg_name_error`/`reject` 的构造路径与 `blood.DiagArg` 传词, 修复提示文风对齐
  `compiler/ir/diag.blood` 行 305/396 现有 sealed 家族(`sealed_use_fix`)。
- 严重度: 全部为错误(reject), 无 warning 档; 不进 `blood lint` 规则表(这是 check 期行为,
  与 `sealed_field_*` 同层)。

## 6. 迁移计划

### 6.1 `flip-visibility` 启用前置条件清单

1. `@sealed` 属性可解析(checker 与 surface 均接受), 样例仓库全量 `blood check` 通过。
2. `sealed_impl`/`sealed_layer` 诊断接入 `blood.Code`、human/scalpel 渲染与 skill drift 测试
   (`compiler/drive/skill_drift_tests.blood` 行 536-537 的 per-code 探针模式)。
3. std 与 pkg 中需要封闭的 trait/service 已逐个补 `@sealed`(评审驱动, 不做自动推导, 见 §4 论据 2)。
4. `effects.md` 更新: "A service is an open interface" 句改为带 `unless marked @sealed` 限定;
   `language.md` Definitions & visibility 补 `@sealed` 一句; `docs/style.md` Planned 段保持原文(它已 lock)。
5. `blood guide language` 与 `guide_data.blood` 同步(参照行 1177 对 flip 的镜像做法)。
6. Migration 桥: 在目标版本 `to-X.Y.Z.blood` 中, `.Note { symbol: ..., message: "mark @sealed before the flip" }` 提示, `from_before` 落在 flip 版本。
7. 以上全部通过后, 才移除 `compiler/drive/cli/rewrite.blood` 行 866-868/896-898 与
   `cli_parse.blood` 行 1130-1134 的 `FLIP_VISIBILITY_DISABLED` 闸门(单 commit), 并让
   `Pass.all()` 放行 `.FlipVisibility`、更新 `pass_tests.blood` 行 46 与 `rewrite_tests.blood` 行 77-80 的排除断言。

### 6.2 `blood rewrite` pass 交互

- `@sealed` 是属性, `explicit-visibility` 与 `flip-visibility`(`vis.blood` 只处理 `blood.Vis`/`vis_span`)
  均不触碰它; 无需改 `rewrite_visibility`。
- 顺序: `explicit-visibility`(加 pub) -> 作者补 `@sealed` -> flip(删 priv + 裸 item 不再产出)。
  `Pass` 枚举顺序(`pass.blood` 行 27-35)不变; `@sealed` 不成为新 pass(它是 check 期语义, 不是文本重写)。
- `RULES.blood` 的 `.Pass` 列表可继续引用既有 pass; `flip-visibility` 在启用前的三路拦截
  (`--pass`/`RULES.blood`/`--to`, rewrite_tests.blood 行 749 断言)保持。

## 7. 测试计划

新增用例(命名沿用仓库"句子式"测试标题风格, 主力放 `compiler/check/sealed_impl_tests.blood`
与 `compiler/check/sealed_layer_tests.blood`, 或并入 `sealed_field_tests.blood` 就近家族):

1. `sealed service 拒绝外部 layer`: 外部包 `layer L: @sealed S needs { S } { .. }` + `provide { L }`
   报 `sealed_layer`。
2. `sealed service 同包 layer 放行`: 声 明包内(同 package identity, 另一文件/子 namespace)
   `layer L: S { .. }` + `provide { L }` 通过。
3. `sealed service 同 workspace 外部源码包 layer 放行`: 同 workspace.blood 下另一 app 包写 layer 通过
   (模型 A 的正向边界)。
4. `sealed service 默认层无需声明即可用`: 消费方 `needs { S }` 并依赖其 default layer 通过——
   `@sealed` 不封使用面, 只封实现面。
5. `sealed trait 拒绝外部 impl`: 外部包 `impl SealedTrait for X` 报 `sealed_impl`。
6. `sealed trait 同包 impl 放行`: 声 明包内 impl 通过; 且泛型约束使用(`fn f<T: SealedTrait>`)不受影响。
7. `@sealed 用在 struct 上报 sealed_wrong_owner`: 精确诊断码 + 修法提示。
8. `namespace 伪装不绕过 sealed 判定`: 外部包文件声明 `namespace victim`(同 ns 不同 pkg identity)
   写 layer/impl 仍被拒(对齐 cap_sandbox_tests.blood 行 3327-3341 的 spoof 防御测试形态)。
9. `seed 密封回程一致性`: 带 `@sealed` 的 def 经 codec encode/decode + sealed re-check 后诊断不漂移
   (对齐 `compiler/check/generic_tests.blood` 行 553 的 sealed parity 测试模式)。
10. `flip 前后属性存留`: `Pass.FlipVisibility` 对含 `@sealed` 的文件运行, 属性文本保持不变
    (扩展 `compiler/rewrite/surface_pass_tests.blood` 行 92 现有 flip 用例)。
11. `diagnostics 漂移`: skill_drift_tests 中为 `sealed_impl`/`sealed_layer` 各加一个 probe,
    断言 guide topic 与消息(模式见行 400-402, 536-537)。

验收标准: 上述用例全部进入 `blood test` 并在 `blood check compiler/own/` 过闸;
`kaizen-check --strict` 与 CI ratchet 通过。

## 8. 开放问题

1. **模型 A 的"同 workspace"在依赖闭合里的精确定义:** transitive dep 的 dep 与 root 是否算同 workspace?
   提案: 只有 root workspace 自有源码(非 fetched 锁定包)算"同 workspace", 但需要确认
   `blood.PkgMeta` 的 trust/origin 字段足以零新缓存键地表达(违反 "canonical caches only" 则要考虑
   签名域影响, 参照 `releases/v0.0.23.md` 行 31 的 `FACTS_SIG_DOMAIN` bump 先例)。
2. **`@sealed` 是否需要覆盖 `bundle` 与 `layer` 自身:** `bundle B = { A, C }` 组合了 service 层;
   若某成员被 `@sealed`, bundle 复用规则如何表述?倾向: bundle 不引入新扩展面, 暂不管控。
3. **未来模型 B 的演进路径:** 若同 workspace 放行被证明过宽(如发布库的用户拿到仓库 monorepo 场景),
   `@sealed(open: [...])` 是否作为 v2 属性参数叠加, 还是改走 `pub fn` 工厂惯例?
4. **flip 与 `@sealed` 是否同一 release:** `@sealed` 先行一个 minor 版本可让生态在 flip 前标注,
   但 Blood 处于 pre-alpha 且零 back-compat, 同 release 打包(属性 + flip 同 `to-X.Y.Z`)可能成本更低。
   需在发布规划时定夺。
5. **`@sealed trait` 与现有 `priv` trait op 的重叠:** UFCS `priv` trait op 已被 `sealed_field_write`
   拦截(`compiler/check/call_tests.blood` 行 34-81)。`@sealed` 落地后, 文档需要明确两者是不同维度,
   避免 guide 里出现两套"sealed"叙事。`skills/blood/references/language.md#visibility` 的措辞需统一。

---

证据文件索引: `docs/style.md`(Visibility), `docs/guide/effects.md`(Services and provide),
`docs/guide/language.md`(Definitions & visibility), `docs/guide/upgrading.md` §4,
`releases/v0.0.23.md`, `compiler/rewrite/vis.blood`, `compiler/rewrite/pass.blood`,
`compiler/drive/cli/rewrite.blood`, `compiler/drive/cli_parse.blood`, `compiler/ir/codes.blood`,
`compiler/check/expr/aggregate.blood`, `compiler/check/cap_sandbox_tests.blood`,
`compiler/check/thread_spawn_tests.blood`, `compiler/check/call_tests.blood`,
`compiler/rewrite/pass_tests.blood`, `compiler/rewrite/migration_tests.blood`,
`compiler/drive/rewrite_tests.blood`, `compiler/drive/guide_data.blood`。
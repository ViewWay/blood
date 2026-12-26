# effects-pipeline — needs/fails/provide 的解析与检查管线

## 模块位置

- 类型/派生/编译期求值：`compiler/check/`、`compiler/derive/`、`compiler/eval/`、`compiler/comptime/`（compiler/README.md 管线表）。
- 服务解析/授权相关诊断在 `compiler/check/`（如 `service_wiring`、`effect_kind_mismatch`）。

## 签名模型

`fn f(x: T) -> U needs { S } fails { E}`：返回类型在最前，之后依次 `needs`/`fails`；测试可推断 `fails`。

- `needs { .. }`：正文使用到的服务/ bundle；禁止 layer/value/fn（诊断 `effect_kind_mismatch`）。
- `fails { .. }`：错误类型，须满足 `Discard`（诊断 `invalid_error_type`）；`fail` 未命名变体 → `unhandled_failure`。
- `requires cond` / `ensures { r => cond }` 是**运行时契约**（AGENTS.md："never oversell boundaries"）。

## 状态机：provide 装配

Root（`main`、测试）以 `provide { L }` 装配；`main` 不把自己 provide 的服务列入 `needs`。

1. 对一个 `provide` 中的依赖**排序**、按 LIFO 丢弃有状态 layer。
2. 包装层 `layer S.Wrap: S needs { S }` 从左到右堆叠在 base 之上，与 base 位置无关（`provide { S.Live, S.Auth, S.Log }` 中 `S.Log` 最贴近正文）。
3. 层可声明 `fails`、绑定 `let` 步骤、注册 `defer`/`errdefer`（一个直接非泛型调用；`errdefer` 不可 fail）；op 可收窄/省略 op 的 `fails`。
4. 服务是**开放接口**：库用 `needs { S }` 提问，任何包都可写 `layer`。package 级约束见 `docs/guide/packages.md`：拉取的包默认无访问权与 C 调用（`Dep { caps, allow_ffi }`）。

## 错误流：? / ?? / try-catch

- `?` 三态分派：Result 上返回 `.Err`（E 必须一致）、fails 上提升、Option 上仅限返回 Option 的函数并返回 `.None`。
- `try { .. } catch { .. }`：以变体名匹配枚举错误；`|` 跨错误类型合并 arm；必须全覆盖或以 `_ => ?`/`_ => v` 收尾。catch 守卫只读（诊断 `invalid_pattern_guard`）。
- `defer`/`errdefer` 按结构化退出逆序展开。

## 踩坑记录

- `SilentCatch`/`EmptyCatchSwallow` 警告吞掉 catch-all 或 `()`/`""` arm。
- 多错误类型的尾 arm `e => ..` 中 `e` 只能再 raise（`fail e`），需按类型分 arm。
- 未捕获失败统一打印 `blood failure:` 并退出 1；v0.0.23 起 uncaught `main` 失败只打印错误类型名。

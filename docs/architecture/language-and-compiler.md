# Language and Compiler

Status: normative

本文依据仓库实际结构描述 Blood 自举编译器的模块职责、数据流与架构红线。规范原文是 [`docs/invariants.md`](../invariants.md) 与根目录 [`AGENTS.md`](../../AGENTS.md)；冲突时以它们为准。各目录的实时职责清单用 `blood map compiler/<dir> --docs` 查询，不要把清单复制进 Markdown。

## 总体形态

Blood 是用 Blood 写的自举编译器（[`compiler/README.md`](../../compiler/README.md)），编译到原生代码与 WebAssembly。目标：从编辑到完整裁决（类型、所有权、可达测试）以秒计（[`README.md`](../../README.md)）。

## 数据流：ingest → syntax → resolve → check/own → bir → llvm/emit

1. **ingest/**：把磁盘上的包与文件读入编译单元（package/manifest 层入口）。
2. **syntax/**：词法与解析，产出唯一 canonical AST 与 parser-owned `Vis`（[`compiler/rewrite/vis.blood`](../../compiler/rewrite/vis.blood) 的注释声明了 Vis 归 parser 所有）。`rewrite/` 与 `lint/` 在此表示之上做机械改写与检查。
3. **resolve/**：名字与定义解析——一个 qualified name 每 package 一个 owner，`pub` 名全局唯一（[`docs/style.md`](../style.md) Lookup and sealing）。它回答"这个名字指向什么"；别的模块缺答案时按 extend-the-owner 红线扩展它，而不是本地镜像。
4. **check/** 与 **own/**：`check/` 做类型检查、效果（`needs`/`fails`）、contracts、闭包推导、cap sandbox 等（目录内 `fails.blood`、`contracts/`、`call_closure_infer_tests.blood` 等）；`own/` 实现 [`docs/features/ownership-spec.md`](../features/ownership-spec.md) 的十六条所有权规则（`flow/`、`live/`、`crossing/`、`scope_escape_tests.blood` 等）。`cfg/`、`prove/` 支撑控制流与验证。
5. **bir/**：Blood 中间表示与验证（`bir.blood`、`bir_verify_tests.blood`），附带既有摘要 owner `digest.blood`、`layout_hash.blood`、`symbol_id.blood`。`ir/` 承载通用 IR 数据。
6. **llvm/、codegen/、emit/、asm/、link/、dev/、dev_arm64/、dev_x64/**：后端与目标代码生成、链接；LLVM emitter 的修改必须用真实 `clang`/`wasm-ld` 验证（`AGENTS.md` Outside judges）。
7. **eval/ 与 comptime/**：编译期求值（`eval/` 的 `interp*.blood`、`consts.blood`、预算机制）与 comptime 确定性检测（`comptime/nondet.blood`）。`derive/` 是 `@derive` 的代码生成（`drv.blood`、`walk.blood`）。
8. **store_v2/、query/、codec/**：增量存储与查询引擎——`Stage<R>` 落盘（`store_v2/` 的 `disk/`、`forest/`、`backing/`、`history.blood`），`codec/` 是编译器字节编解码 owner。
9. **drive/、drive_core/、diag/、print/、find/、lsp/、runner/**：CLI 驱动（`drive/cli_parse.blood` 的 `VERB_SPECS`）、诊断输出、格式化（`print/` 独占）、定义查找、语言服务器、测试运行器。

端到端一次编辑走完 ingest→syntax→resolve→check/own→bir→后端得到完整裁决；未变的子树由 `Stage<R>`/store_v2 剪枝缓存复用——这是"秒级编辑到裁决"的结构基础。

## 架构红线

### Canonical caches only

编译器缓存只允许复用 `Stage<R>`、`compiler/store_v2/` 或既有 pruned cache；禁止新增 bespoke cache、`*_DOMAIN` 常量，禁止在 digest 与 store owner 之外裸调 `std.hash.Blake3.derive_key` 等原始 BLAKE3（`AGENTS.md` Canonical caches only；细则见 [`docs/invariants.md`](../invariants.md)）。摘要计算走 `compiler/bir/digest.blood`、`layout_hash.blood` 与 store owner。lint 配置 `blood-lint.json` 的 `cache_keys: true` 检查 compiler cache keys（[`docs/style.md`](../style.md) 第 7 节）。

### Extend the owner, never mirror locally

若 `compiler/resolve/`、`compiler/check/`、`compiler/own/` 或其他 owner 缺一个答案或 helper：扩展 owner，或停下并上报上游缺口——即使是为了避免一次 cache/wire bump，也不许在本地留副本（`AGENTS.md` Invariants）。同理：规则码的唯一 owner 是 `compiler/lint/types.blood` 的 `RULE_META`；格式化只归 `compiler/print/`。

### 零 unsafe

`.blood` 源码中零 `unsafe`；堆 owner 显式 `.clone()`；不得新增运行时 trap 的 `pub` 构造器——声明 `fails` 或返回 `Option`（`Result` 仅用于存储结果或归还未消费的 `move` 输入）（`AGENTS.md` Zero unsafe；规则全文见 [`docs/features/ownership-spec.md`](../features/ownership-spec.md)）。

### 预 alpha、零向后兼容

1.0 之前：无 `@deprecated`、兼容层、legacy wrapper、死枚举（语法、内部 API、CLI flag、`B2_*` env、wire codec）。删旧路径、重定向测试、同提交清扫调用方/文档/`tools/`/`.github/workflows/`。例外只走 `tools/kaizen-check` 的白名单通道：外部协议 parity（`kaizen:allow-compat`）或带删除触发器的 `compat: expires:` 例外（`AGENTS.md` Pre-alpha）。

### Eval-gated DX

格式化、诊断、语法/DX 变更必须在 agent eval 上测试；保持唯一 canonical AST，按"测得的 eval 摩擦 vs 编译器成本"选择 hard-reject 还是 warn-and-normalize（`AGENTS.md` Eval-gated DX）。相关条目级规格见 [`docs/specs/language-design-specs.md`](../specs/language-design-specs.md)。

### 其他硬约束

- **One canonical thing**：一个概念一个类型/API/knob/flag；未实现的 CLI flag 不进 `--help`。
- **Effects & honest boundaries**：不在 trait impl 上加未声明的 `needs`；不扩宽 `Host` 与 `std.os.Libc`（用细粒度 `std.sys.*`）；不过度承诺边界（`allow_ffi: true` 是可信 native 代码，`requires`/`ensures` 是运行时契约）。
- **语言与工具统一用 Blood 写**：新增 `.sh`/`.ps1`/`.py`/重 `.yml` 违规；Rust 仅限 `bench/` 白名单路径。
- **Outside judges**：LLVM emitter 用真实 `clang`/`wasm-ld` 验证，parser 改动跑全仓，runtime/allocator 改动用 `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`；改 verb/诊断码/教学形态跑 `compiler/drive/skill_drift_tests.blood` 与 `blood-dev check-examples`。

## 快速验证命令

```sh
blood test compiler/own/strict_tests.blood         # 所有权改动
blood test compiler/syntax/parse_expr_tests.blood  # 语法改动
blood check compiler/own/ && blood lint compiler/own/  # 收尾门
blood build --dev blood.drive.main -o /tmp/blood-new   # 自举开发构建
```

完整工作流见 [`docs/compiler-workflow.md`](../compiler-workflow.md)。

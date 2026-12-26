# Architecture

本目录描述 Blood 编译器与工具链的**架构与红线**：模块职责、数据流、以及实现时不得违反的不变量。

## 文件

| 文件 | 内容 |
|---|---|
| [`language-and-compiler.md`](language-and-compiler.md) | 编译器模块职责（依据 `compiler/` 实际目录）、端到端数据流、canonical caches / extend-the-owner / 零 unsafe / 预alpha零兼容 / eval-gated DX 等架构红线 |

## 相关规范文件

- 架构不变量的规范原文：[`docs/invariants.md`](../invariants.md)（本目录文章是对它的展开，冲突时以 invariants 为准）。
- 需求与验收标准：[`docs/specs/`](../specs/README.md)。
- 编译器工作流与缓存：[`docs/compiler-workflow.md`](../compiler-workflow.md)。

# implementation — 关键模块实现说明

记录核心算法、状态机、关键接口与踩坑记录。所有说明以仓库当前代码为准；条目须引用 compiler/ 下的实际目录或文件，可读不了的内容不写。

## 条目

- [ownership-checker.md](ownership-checker.md) — 基于 origins 摘要的所有权检查器
- [effects-pipeline.md](effects-pipeline.md) — needs/fails/provide 的解析与检查管线
- [incremental-store.md](incremental-store.md) — 增量检查与规范缓存（store_v2 / Stage<R>）

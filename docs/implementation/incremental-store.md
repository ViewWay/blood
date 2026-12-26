# incremental-store — 增量检查与规范缓存

## 模块位置

- `compiler/store_v2/`（存储分区）、`compiler/query/`（查询引擎）、`compiler/codec/`（序列化）、`compiler/drive/` + `compiler/drive_core/`（CLI 驱动，`VERB_SPECS` 在 `compiler/drive/cli_parse.blood`）。

## 设计要点

- **Stage<R>** 是规范缓存入口：AGENTS.md "Canonical caches only" 规定编译期缓存必须复用 `Stage<R>`、`compiler/store_v2/` 或既有 pruned cache；禁止 bespoke cache、`*_DOMAIN` 常量、在 digest/store owner 之外裸调 `std.hash.Blake3.derive_key`。
- **测试选择**：`blood test` 跳过"结果不可能变化"的测试；`blood check` 复用先前结果（README："Incremental checks"，仓库自体 360 万行下单行改动约 0.2s）。
- **workspace 缓存布局（v0.0.23）**：默认存储已迁至 `<cache>/v1/ws/<key>/f36/`（`--slot`、`BLOOD_CACHE_DIR`）；锁定包在 `<cache>/v1/pkgs/`；`BLOOD_CACHE_MAX_GB`（默认 10 GiB）只自动清理部分分区，`v1/ws/` 的自动清理与跨 worktree 共享计划于 v0.0.24（releases/v0.0.23.md）。

## 版本/域常量（v0.0.23 现值）

`CACHE_FORMAT` 34→36、`PROBE_VERSION` 23→25、`FACTS_SIG_DOMAIN` v13→v15（`WIRE_VERSION` 31、`SIG_HASH_DOMAIN` b2.sig.v16）。二进制 on-disk 头仅在旧本地缓存会误读字节时 bump（AGENTS.md）。

## 踩坑记录

- `rm -rf .blood` 与 `git worktree remove` 尚不会释放 `v1/ws/`；CI 缓存应缓存 `BLOOD_CACHE_DIR`。
- 旧 `.blood/` 目录与 `BLOOD_DB` 越权变通均不兼容 `--slot`（`BLOOD_DB` 计划 2027-01-23 移除，#3969）。
- 硬化措施：`memo.tmp` 独占创建、缓存打开拒绝 symlink（v0.0.23 Hardening）。

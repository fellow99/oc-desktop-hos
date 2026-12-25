# patches/v2.5.1 — oc-desktop-hos 上游幂等补丁

基线：opencode **v2.5.1**（tag `v2.5.1` / 提交 `d98c6c183c` / 分支 `Branch_v2.5.1`）。
由 `scripts/build-opencode.mjs` 阶段 ① 幂等应用到 `../opencode`，再由阶段 ③ 构建产物。

| 补丁 | 落点 | 作用 | 为什么上游不能直接接受 | v2.4.1 迁移 |
| --- | --- | --- | --- | --- |
| `0001-node-target-ohos` | `packages/cli/vite.node.config.ts` | `OPENCODE_NODE_TARGET` 覆盖 + `ohos` 条件优先 | 上游只支持三平台 + node26 SEA | 原样 |
| `0002-sqlite-ohos` | `packages/core/package.json` + `database/sqlite.ohos.ts` | `#sqlite` 增 ohos 变体；better-sqlite3 优先、`node:sqlite` 兜底 | 鸿蒙 Node 不含 sqlite 绑定，上游 `sqlite.node.ts` 静态引用 `node:sqlite` | **重生成** |
| `0003-runtime-stubs-ohos` | `packages/core/package.json` + `pty.ohos.ts` / `binary.ohos.ts` | PTY / 二进制打桩（`available=false`） | 上游无 ohos 原生 pty | 原样 |
| `0004-tui-zed-sqlite-ohos` | `packages/tui/package.json` + `editor-zed-sqlite.ohos.ts` | `#zed-sqlite` 增 ohos 变体 | 同上 | 原样 |
| `0005-string-width-ohos` | `packages/tui/package.json` + `util/string-width.ohos.ts` | `#string-width` 增 ohos 变体 | 同上 | 原样 |
| `0006-shell-select-ohos` | `packages/core/src/shell/select.ts` | `stat()` 吞 `EACCES` + `OC_SHELL_FALLBACK` | 上游未处理应用域 `EACCES` | **重生成** |

## 0002 为什么必须重生成（本轮关键结论）

v2.3.0 删除了共享基类 `packages/core/src/database/sqlite.ts`：每个平台变体现在各自导出
`supportsTuningPragmas` / `supportsForeignKeyToggle` / `sqliteLayer` / `resultCode`。
v2.2.5 的 `0002` 在 v2.4.1 上 **`git apply --check` 会通过**，但它 `import { Sqlite } from "./sqlite.js"`
—— 该模块已不存在，属"能打上、编不过"的假通过。

新版按上游 `sqlite.workerd.ts` 的结构自行构建 `Connection`（`prepare` / `execute` / `executeValues` /
`executeUnprepared` / `executeStream`），再用 `SqlClient.makeSqliteAcquirers` + `SqlClient.make`
组装客户端；事务走上默认 `BEGIN IMMEDIATE` / `COMMIT` / `SAVEPOINT`。
`resultCode()` 把 better-sqlite3 的 `SQLITE_*` 名称映射为数字主码（`StorageFailure` 只读低字节）。

## v2.4.1 → v2.5.1 迁移记录

上游漂移 1214 提交 / 5870 文件。本轮 6 条补丁 `git apply --check` 全部干净通过，
原文迁移；无重生成、无重做。

- **原样复用（5 条）**：`0001` / `0003` / `0004` / `0005` / `0006`→重生成（见下）。
- **重生成（2 条）**：`0002`（基类删除）、`0006`（`select.ts` 上游重构）。
- **本轮未迁移（2 条，⬜ 待重做）**：`0007-workspace-roots-picker`、`0008-git-credentials-settings`
  —— v2.3.0 起 `workspaces/selection` 与 `settings` 均重构为状态机，需在新架构上重做（见
  `specs/011-version-2.4.1/tasks.md` T1-5 / T1-7）。两者自门控，缺失时完整回退上游行为。
- `patches/v2.3.0/` 作为半升级历史锚点**保留不删**。

## 验证（2026-11-25）

- `build-opencode.mjs`（bun **1.4.5**，上游要求 ^1.4.4）：
  6/6 补丁应用 → bundle（`--bundle-only`）→ collect（品牌化断言 **37 项**全绿，better-sqlite3 12.4.5 物化）
  → `opencode-dist.tar.gz` 36.8 MB / 63 条目 sha256 校验通过。
- `smoke-node22.mjs`（Node v22.17.0）：`--version` / `--help`、`/api/info` 200、`/` 200（9461 B）、
  `/api/event` 首事件 `server.connected` —— 全绿。

# patches/v2.3.0 —— opencode v2.3.0 上游补丁（运行时/核心 6 条；功能补丁待续）

本目录是**上游补丁**（不是构建脚本）。由 `scripts/build-opencode.mjs` 阶段 ① 幂等应用到 `../opencode`，
再由阶段 ③ 构建产物。契约见 `docs/工程规划-V2.md` §3.5 / §3.6 / §6.2 / §7.4。

## 基线（改动与验证的唯一基准）

| 项 | 值 |
|---|---|
| 仓库 | `../opencode`（上游，submodule） |
| tag | **v2.3.0** |
| 提交 | **a6b15d33**（`release: v2.3.0`），分支 `Branch_v2.3.0` |
| 构建 bun | 上游 `packageManager=bun@1.4.4` |

换基线必须**新建** `patches/<新 tag>/` 目录重生成补丁（`build-opencode.mjs` 的
`EXPECTED_BASELINE=a6b15d33` 前置校验）。

## v2.2.5 → v2.3.0 迁移记录（需求 101-version-2.3.0，2026-11-15）

v2.2.5 → v2.3.0 上游漂移 **890 个提交**。逐条在新基线 `git apply --check` / 实测结论：

- **原样复用（5 条）**：`0001` / `0003` / `0004` / `0005` / `0006`（对 v2.3.0 干净应用）。
- **重生成（1 条）**：
  - `0002-sqlite-ohos`：v2.3.0 **删除共享基类 `database/sqlite.ts`**，`effect` SQL 层重构
    （`sqlite.node.ts` 现仅 12 行，走 `@effect/sql-sqlite-node`）。鸿蒙变体按上游
    `sqlite.workerd.ts` 模式自行构建 `Connection` 交给 `SqlClient.make`（`makeSqliteAcquirers` +
    `Statement.makeCompilerSqlite`），保留 better-sqlite3 / node:sqlite 双后端。host 侧
    Node 22.17 冒烟全绿。

### 功能补丁（待续——需要在新架构上重做）

| 编号 | 作用 | v2.3.0 状态 |
|---|---|---|
| `0007-workspace-roots-picker` | 四主目录选择器（需求 203） | **待重做**：v2.3.0 目录选择器重构为显式状态机（`tree-machine.ts`/`combobox-machine.ts`，提交 `795ffefd85`），imperative 钩子失效；需在状态机架构上重做 |
| `0008-git-credentials-settings` | 设置→Git 凭据页（需求 204） | **待重做**：v2.3.0 设置 UI 重构为状态机（提交 `62103`），`settings/shell.tsx` 结构漂移 |

两者均为**自门控**功能（RPC/插件不可达时完整回退上游行为），故 v2.3.0 基座升级可先落地
（如上 6 条运行时补丁，host 门禁全绿）；功能补丁作为后续专项（建议配合真机回归完成）。

## 验证记录（2026-11-15）

- 干净 v2.3.0 树上 6 条逐条 `git apply --check` 通过；按序全应用后逐条
  `git apply --reverse --check` 通过（幂等往返；补丁集已用独立 worktree 验证）。
- `build-opencode.mjs` 全流程绿：baseline 校验 → 打补丁 → bun install → Vite bundle
  (`opencode.mjs` + `app-archive.bin` 24.8 MB) → collect-opencode（37 项品牌化断言全绿，
  `opencode-dist.tar.gz` sha256 归档 63 条）→ smoke-node22（CLI 自检、`/api/info`、`GET /`、
  `/api/event server.connected` 全过）。

## 补丁清单（v2.3.0）

| 编号 | 落点文件 | 作用（摘要） | 迁移 |
|---|---|---|---|
| `0001-node-target-ohos.patch` | `packages/cli/vite.node.config.ts` | `OPENCODE_NODE_TARGET` 覆盖 + `ohos` 条件优先 | 原样 |
| `0002-sqlite-ohos.patch` | `packages/core/package.json` + `database/sqlite.ohos.ts` | v2.3.0 鸿蒙 sqlite 后端（自建 Connection + SqlClient.make） | **重生成** |
| `0003-runtime-stubs-ohos.patch` | `packages/core/package.json` + `pty.ohos.ts`/`binary.ohos.ts` | PTY/二进制打桩（available=false） | 原样 |
| `0004-tui-zed-sqlite-ohos.patch` | `packages/tui/package.json` + `editor-zed-sqlite.ohos.ts` | `#zed-sqlite` 增 ohos 变体 | 原样 |
| `0005-string-width-ohos.patch` | `packages/tui/package.json` + `util/string-width.ohos.ts` | `#string-width` 增 ohos 变体 | 原样 |
| `0006-shell-select-ohos.patch` | `packages/core/src/shell/select.ts` | stat 错误处理 + `OC_SHELL_FALLBACK` | 原样 |

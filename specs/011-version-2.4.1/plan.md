# 011-version-2.4.1 技术方案（oc-desktop-hos，As-Built）

> 对应规格：[spec.md](./spec.md) ｜ 最后更新：2026-11-25

## 1. 基线

| 项 | 值 |
|---|---|
| 上游 | `opencode` submodule，tag `v2.4.1` / `6f0514052a` / `Branch_v2.4.1` |
| 应用 | `2.4.1` / `20401` |
| 补丁 | `patches/v2.4.1/`（6 条；历史目录只读） |
| 构建 bun | 1.4.5（上游要求 ^1.4.4；`.cache` 内 1.4.2 不可用） |

## 2. 补丁矩阵

| 补丁 | 迁移 |
|---|---|
| `0001-node-target-ohos` | 原样 |
| `0002-sqlite-ohos` | **重生成**（上游删除 `database/sqlite.ts` 基类） |
| `0003-runtime-stubs-ohos` | 原样 |
| `0004-tui-zed-sqlite-ohos` | 原样 |
| `0005-string-width-ohos` | 原样 |
| `0006-shell-select-ohos` | **重生成** |
| `0007-workspace-roots-picker` | ⬜ 待重做 |
| `0008-git-credentials-settings` | ⬜ 待重做 |

## 3. 命令链

```bash
OPENCODE_NODE_TARGET=node22 node scripts/build-opencode.mjs --skip-install --bun <bun-1.4.5>
node scripts/smoke-node22.mjs
pwsh -File scripts/build-debug.ps1   # 需 signing.debug.local.json
```

## 4. 结果

- 补丁 6/6 应用；bundle（node22）成功。
- collect：品牌化断言 37 项全绿；better-sqlite3 12.4.5 物化；`opencode-dist.tar.gz` 36.8 MB / 63 条目校验通过。
- `smoke-node22`（Node v22.17.0）全绿：`--version`/`--help`、`/api/info` 200、`/` 200（9461 B）、SSE `server.connected`。
- `0002` 新版适配：`Layer.scoped` 在 effect 4.1.0 不存在 → `Layer.effect`（首版构建期即暴露，已修）。
- 未出 HAP：无签名材料（`signing.debug.local.json` 缺失）。

## 5. 待收敛项

| # | 项 | 状态 | 建议 |
|---|---|---|---|
| V-01 | `0007` / `0008` 在新状态机上重做 | ⬜ | 同 ark |
| V-02 | HAP 构建（签名材料） | ⬜ | 放入 `signing.debug.local.json` 后跑 `build-debug.ps1` |
| V-03 | 鸿蒙真机回归 | ⬜ | 依赖 V-02 |
| V-04 | `patches/v2.3.0/` 是否清理 | 待定 | 本轮按决策保留 |

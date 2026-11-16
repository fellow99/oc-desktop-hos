# AGENTS.md — oc-desktop-hos（Electron on HarmonyOS Edition）

> 本文件定义了本工程中 AI Agent 必须遵守的规范与工作流程。
> 父工程总纲见 [`../AGENTS.md`](../AGENTS.md)；本文件聚焦本版别特有约束。

---

## 一、工程定位

**Electron on HarmonyOS Edition** —— OC Desktop 的两个鸿蒙版别之一（另一个是 [`../oc-desktop-ark`](../oc-desktop-ark)）。
用 `harmonypc-electron` 提供的 Electron-on-HarmonyOS 运行时承载 **opencode v2 服务端**，渲染层以 **ArkWeb（目标）/ Chromium（回退）** 同源加载 v2 Web UI，打包为可签名分发的 HAP。

| 项 | 值 |
|---|---|
| 应用名 / bundleName | **OC Desktop** / `top.fellow99.oc.OCDesktopHos` |
| 版本 | `2.2.5` / `versionCode 20205` |
| 目标设备 | `2in1` / `tablet` |
| 上游基线 | opencode **v2.2.5**（`9bbb8ce18c` / `Branch_v2.2.5`） |
| 运行时 | Electron 37（Node 22.17 / Chromium 138 / ABI v138）；Electron 40（Node 24.11）为触发式备选 |
| 规划 | `docs/工程规划-V2.md`（**唯一设计依据**） |
| 规格 | `specs/README.md`（项目级 + 21 个模块） |

> 本工程**非 opencode 团队构建**，与上游无隶属关系；opencode 仅是其桌面形态在鸿蒙上的第三方移植。

---

## 二、目录结构

```
AppScope/            应用级配置（bundleName / 版本 / 图标 / 显示名）
electron/            entry 模块：运行时 SO + Chromium 资源 + Ability 装配（collect-runtime 投放）
web_engine/          HAR：ArkTS 桥接层 + resfile 承载应用产物（含 opencode-dist.tar.gz）
src-main/            Electron 主进程源码（main.js / sidecar.js / tar-extract.js）
scripts/             构建流水线（collect-runtime / collect-app / build-opencode）
patches/v2.2.5/      对上游的幂等补丁（含 README；v2.1.2 / v2.0.26 为历史锚点）
runtime-overlays/    copy 后回盖白名单（模块清单 / 显示名资源）
specs/               NNN-name/{spec.md,plan.md} 规格体系
docs/                工程规划 + 四件套（能力清单 / ACL / toybox / 真机验证）
plugins/ skills/     壳专用插件与技能（Phase 2）
```

---

## 三、构建流水线（host 侧 Windows；任一失败即中止，绝不静默降级）

```powershell
# 0) 前置：DevEco Studio（hvigor/ohpm/node/sdk）、bun、git；工程与 ../opencode、../harmonypc-electron-versions 同盘符
$env:DEVECO_SDK_HOME = "D:\oh-workspace\DevEco Studio\sdk"

# ① 收集运行时（发行版归档 → electron/ + web_engine/ + SO + Chromium 资源 + libc++_shared.so；应用 overlay；跑守卫）
node scripts\collect-runtime.mjs

# ② 收集壳应用层（把 plugins/oc-plugin-* 投放进 resfile + sha256 校验 + node --check + 静态断言）
node scripts\collect-app.mjs

# ③ 构建 opencode Node 产物（幂等打补丁 → bun install → build-node --target=linux-arm64 --bundle-only）
node scripts\build-opencode.mjs

# ④ host 门禁与打包（smoke / 载荷指纹 / 品牌断言 → assembleHap）
```

---

## 四、CodeGraph 代码地图（规范）

### 4.1 索引
- 本工程根目录已有**独立** `.codegraph/` 索引；父工程根目录另有聚合索引。
- 验证：`codegraph status`；缺索引 `codegraph init -i`。

### 4.2 查询
- 本工程内检索 → 在本目录执行；跨子工程（如 ark 同名 `EntryAbility`）→ 到父工程目录。
- **优先使用 codegraph**（代码库探索铁律），grep/Read 仅作细节确认。

### 4.3 更新（强约束）
> 本工程**已配置 `post-commit` 钩子**，提交后自动 `codegraph sync`。

```bash
# 改完代码后（本工程内）
cd /d/opencode-workspace/oc-desktop-hos && codegraph sync
# 再到父工程，让聚合索引同步
cd /d/opencode-workspace && codegraph sync
```

- 日常 `codegraph sync`（增量）；切换分支/大重构 `codegraph index`（全量）。
- 锁残留 `codegraph unlock`。

---

## 五、规格体系（specs）

本工程 `specs/` 模块（部分）：
- **基础（1XX）**：`101-runtime-host`、`102-artifact-bootstrap`、`103-render-channel`、`105-request-hooks`、`108-signing-identity`、`111-lifecycle`、`112-build-pipeline`、`113-server-ui-load`、`114-workspace-auth`、`115-data-dirs-sqlite`
- **插件（2XX）**：`201-plugin-runtime`、`202-skill-runtime-capabilities`、`203-plugin-workspace-picker`、`204-plugin-git`、`206-js-tools`、`207-plugin-shell`
- **公共（0XX）**：`011-version-*`、`013-branding`

规范编写用 `specs-as-built`；开发用 `specs-based-devflow`；规格说明用 `speckit-*`。权威顺序：父宪法 → 父 overall → 本文档工程规划 → 本文档 overall → 模块 spec/plan。

---

## 六、鸿蒙开发规范

- 写 ArkTS/ArkUI/Stage 模型代码（UIAbility、AbilityStage）**必须用 `harmonyos-app-dev`** 技能（含代码审查/安全审计/质量门禁）。
- 设备/模拟器操作、`hdc`/`aa`/`bm install`/`hilog`/`uitest` 等 **必须用 `harmonyos-app-testing`** 技能。
- 两技能按场景互斥使用，不得混用。

---

## 七、通用规范
- 中文交互/文档/提交注释；英文代码与术语。
- Git 提交用 Conventional Commits（加载 `git-commit` 技能，11 种 type，≤72 字符，禁 `--no-verify`）。
- 严禁提交敏感信息；禁 `as any`/`@ts-ignore`/空 `catch`。
- 多步骤任务先建 Todo；修复 Bug 只做最小改动；`opencode/` 只读，改动走 `patches/`。
- 调试用 `systematic-debugging`；代码审查用 `requesting/receiving-code-review`；需求规划用 `brainstorming`。

---
> **最后更新**：2026-11-02 · 上游基线 v2.2.5

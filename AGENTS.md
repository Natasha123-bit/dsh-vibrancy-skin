# AGENTS.md — 在本仓库里干活前先读

## 这是什么

DSH Desktop 的**纯 CSS 注入插件**：没有构建步骤、没有依赖、不发网络请求，只是往桌面外壳里注入样式表
（前三张常驻 / 第 4 张「背景图」按需，外加一个设置页），把若干表面染成磨砂玻璃。仓库地址 `~/Documents/DSH-Projects/dsh-vibrancy-skin`
（2026-10-04 从 `~/Documents/DSH-Default/dsh-vibrancy-skin` 迁来，旧路径现为指向本仓库的软链）。

## 文件地图

| 文件 | 作用 |
| --- | --- |
| `client.js` | **唯一的真源码**：全部逻辑 + 四张样式表（sheet 1 基础层，含 v1.5.2 半透明表面 / sheet 2 面板层 / sheet 3 深层玻璃 / sheet 4 背景图装饰层） |
| `index.js` | 宿主侧插件入口（极小） |
| `package.json` | manifest：`dsh.client.platform` / `dsh.bundle.patch` / `exports["./client"]` / `version` |
| `cordis.patch.yml` | 插件管理器用的挂载补丁 |
| `market/awesome-entry.yml` | 投稿 awesome-dsh-plugin 的条目草稿（`category: theme`）；市场展示文案以它为准 |
| `smoke-test.mjs` | 纯静态断言（当前 288 条），改 `client.js` 必跑 |
| `verify.sh` | 活体安装核对（当前 **83** 项）：源码↔安装 md5、profile 挂载、宿主日志（`~/.dsh/logs/desktop-next.log`）、sheet 完整性、NEXT 门控与锚点、背景图层、版本号 |
| `visual-bg.mjs` | 背景图表的视觉样张（headless Chromium，输出 `/tmp/dsh-bg-preview.png`），不参与验收门禁 |
| `rollback.sh` | 回滚辅助 |
| `README.md` | 用户向说明：这是什么 / 装 / 用 / FAQ（面向第一次接触的人） |
| `docs/DEVELOPMENT.md` | 设计不变量 + 逐条实证、手动安装 / 回滚、验收清单、兼容性校验（原文 README） |
| `STATE.md` | 逐版 delta / 实测记录 / 改过盘上哪些文件 |
| `CHANGELOG.md` | 版本时间线与**历史完整性声明** |
| `.backup/` | 真回滚点：v1.2.0 快照、v1.2.0 tar.gz、迁前整包快照、profile 侧文件备份 |

## 部署模型（别误改）

```
~/.dsh/profiles/desktop/node_modules/dsh-vibrancy-skin  →  软链  →  本仓库
~/.dsh/profiles/desktop/package.json  →  "dsh-vibrancy-skin": "link:<本仓库绝对路径>"
```

**改本仓库 = 改活体安装**：没有拷贝步骤，也没有第二份要同步的副本。用户 `Cmd+R` 后生效。
`verify.sh` 的第 1 节就是拿两边 md5 对撞来证明这一点。

## 硬规则

1. **绝不跑 `pnpm install`**（在 profile 里跑过一次并炸出 `ERR_PNPM_UNEXPECTED_STORE`）。挂载靠软链，不靠安装。
2. 改 `client.js` 后必须两条都绿：`node smoke-test.mjs`（v1.7.1 起 288/288，以实测 ✓ 计数为准）与 `bash verify.sh`（v1.7.1 起 83 项）；
   再确认 `md5 -q client.js` 与 `~/.dsh/profiles/desktop/node_modules/dsh-vibrancy-skin/client.js` 一致。
3. **禁止 `backdrop-filter`**：在透明 vibrancy 窗口上会变成灰雾（`verify.sh` 有专门断言，写了就红）。
   背景图那层的 `filter: blur()` 只模糊图片自己的像素，不是采样窗口后面，别混为一谈（见 docs/DEVELOPMENT.md §1.3）。
4. 所有选择器必须挂在**门控根元素**下（v1.6.0 起是 `html[data-platform="darwin"]:not([data-next-material="off"])`——官方 DeepSeek Harness 客户端从不写 `data-next-material`，同样命中；v1.5.2 及更早是 exact `html[data-platform="darwin"][data-next-material="transparent"]`，v1.3.2 及更早是 `<body data-dsh-desktop-*>`），并落在正确的 sheet；总开关必须能整张摘掉
   （smoke-test 校验作用域与 sheet 结构，`:is(a, b, c)` 这类选择器已被 `parseRules()` 括号感知解析处理）。
5. **不要声明 `peerDependencies`**：manifest 里一旦有 peer，就会被内核的插件兼容性校验纳入判定，
   内核升版可能导致**整个插件被拒绝加载**（比"样式失效"严重得多）。判定源码与逐包核对见 docs/DEVELOPMENT.md §6。
6. 弹层不透明靠 sheet 1 的上游 token 快照 + `:is(dialog, [role="dialog"], [role="alertdialog"])` 规则；
   **不要**改成写死 `background`（挡掉换主题），也**不要**绑定某个第三方面板自己的作用域
   （第三方 DOM 位置会变，且在本插件作用域外是空操作）。
7. 版本号三处同步：`package.json` / `verify.sh` 第 8 节期望值 / docs/DEVELOPMENT.md + STATE 的 delta 记录。
8. 动盘（profile 的 `package.json`、软链、日志）之前先备份，按 `rollback.sh` 的约定来。
9. 提交信息用 `vX.Y.Z: 摘要`；同一提交里同步更新 README（为什么）/ STATE（改了什么）/ CHANGELOG（什么时候）。
10. `verify.sh` 是**自定位**的（`SRC="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"`），别把绝对路径写回去。

## 当前状态（2026-12-23）

- 版本 **v1.7.1**，`client.js` md5 `a8cb9d183e720570aa197c40663e5e28`（2488 行）；git `main`（跟踪 `origin` → `https://github.com/Natasha123-bit/dsh-vibrancy-skin`），tag `v1.2.0` / `v1.3.2`。
- 环境（2026-11-07）：**DSH NEXT 2.0.22-next**（宿主端口 127.0.0.1:64769）/
  `@deepseek-ai/dsh*` **0.2.2-rc.1**；`@deepseek-ai/*` 从 `app.asar/node_modules` 解析。
  本插件对 0.2.x 无需豁免，profile 里没有 `compatibility.json`。
  官方 `/Applications/DeepSeek Harness.app`（bundle `com.deepseek.dsh`）同为 0.2.2-rc.1，
  与 NEXT 共用 `~/.dsh/profiles/desktop`（`dependencies` 是 `link:` 软链）→ 无需重装。
  （2026-12-23：用户告知 NEXT 已更新，实测运行的是 **2.0.29-next**；本插件 v1.7.0 的验收在 2.0.29-next 下进行。）
  2026-12-23 发布：`main` 已 push 到 GitHub（`4da6f90` 起），npm latest = **dsh-vibrancy-skin@1.7.1**，GitHub Release **v1.7.1**（Latest，tag → `e592891`）。插件市场（awesome-dsh-plugin）的 version 取自 npm latest 的夜间 probe，下一轮构建自动更新（无法手动 dispatch，需该仓库 admin）。
- **v1.7.1 是强调块规则适配新内核**：NEXT 2.0.29-next 把 markdown 的 CSS-module 类从 `_markdown_<hash>` 改成 `_<hash>_markdown`（`_51vswG_markdown`），旧选择器 `[class*="_markdown_"]` 失配 → 强调块回落实色（「颜色变深」）且滑块无效；改为 `[class*="_markdown"]`（新旧都匹配）。静态侧 288/288 + 83 ✓/0 ✗；窗口观感待用户 `Cmd+R` 确认。
- **v1.7.0 是强调块（行内代码）可调 / 自适应**：默认自动档 `CODE_AUTO_TIERS = { solid: 30, balanced: 45, frost: 60, wallpaper: 70 }`
  （wallpaper 需 `bgMode==="wallpaper" && bgUrl!==null`，否则按 tint 55/30 分 solid/balanced/frost），
  写成 `<body>` 上的 `--dsh-vib-inline-code-opacity` / `--dsh-vib-inline-code-color`；
  设置页末尾「高级」抽屉（`<details class="dshVibrancyAdvanced">`，内联样式，不依赖 `SETTINGS_CSS`）里依次是
  **磨砂度 → 微调 → 强调块**三组（磨砂度/微调是用户二轮要求从主页面挪进来的，DOM id 与行为不变）；
  强调块组含手动滑杆 0–100、取色器、跟随主题、恢复默认；localStorage `dsh-vibrancy-skin:code-{auto,opacity,color}` 默认 `true / 45 / null`。
  主页面只剩 外观 / 背景图 / 侧边栏 / 强度 四组。静态侧验收 287/287 + 82 ✓/0 ✗；窗口观感待用户 `Cmd+R` 确认。
  详见 STATE.md 的 v1.7.0 delta 与 docs/DEVELOPMENT.md §1.3。
- **v1.6.1 是官方客户端设置页修复**：官方壳丢掉了 `dshDesktopSettings*` 样式层（Next 由
  `<style id="dsh-desktop-settings-styles">` 注入，563 行 / 17,653 字符），插件自带逐字拷贝的
  `SETTINGS_CSS`，`ensureSettingsStyles()` 仅在宿主 id 缺失时懒安装；Next 一行不注入，dispose 摘自身。
  静态侧验收 230/230 + 69/0；官方客户端设置页观感已由用户 `Cmd+R` 确认（2026-11-07）。详见 STATE.md 的 v1.6.1 delta 与 docs/DEVELOPMENT.md §1.0.3。
- **v1.6.0 是官方客户端适配**：29 处门控字面量放宽为 `html[data-platform="darwin"]:not([data-next-material="off"])`
  （官方客户端从不写 `data-next-material`，旧 exact `transparent` 在官方下整片失效），设置页 active 判定同步为
  `nextMaterial !== "off"`。静态侧验收 224/224 + 63/0，真实 CSS 引擎五用例通过；窗口观感已由用户在官方客户端确认（2026-11-07）。详见 STATE.md 的 v1.6.0 delta 与 docs/DEVELOPMENT.md §1.0.2。
- **v1.5.2 是五处表面半透明**：用户气泡 58%、输入框 64%、文件编辑块 52%（hover 70%）、
  cost 侧栏卡片 44% + 内层透明、`cm-bbox` 50% 兜底、`cm-chip` 42%、`cm-stat-entry` 46%，
  全部 `color-mix` 原 token。静态侧验收 221/221 + 62/0，临时 mock 样张通过；窗口观感已确认（2026-11-07）。
  详见 STATE.md 的 v1.5.2 delta。
- **v1.5.1 是磨砂度 + 行内代码**：第 4 张表改用 `blur(var(--dsh-vib-frost, 36px))`，设置页新增
  「磨砂度」0–100 滑杆（`desktop` 模式下置灰）；sheet 1 把行内代码背景改成 45% `color-mix` 半透明
  （围栏代码块不动）。静态侧验收 204/204 + 42/0。详见 STATE.md 的 v1.5.1 delta。
- **v1.5.0 是背景图**：新增「透到桌面 / 透到壁纸」模式，壁纸 = 上传图压缩后存 IndexedDB，
  由第 4 张表铺 `body::before` 做玻璃底图（模糊半径 v1.5.1 起可调，不是 `backdrop-filter`）。
  静态侧验收 168/168 + 36/0，视觉样张通过；窗口观感已确认（2026-11-07）。详见 STATE.md 的 v1.5.0 delta。
- **v1.4.0 是 DSH NEXT 适配**：门控从 `<body data-dsh-desktop-*>` 搬到
  `html[data-platform][data-next-material]`，外壳类名换成 AppFrame 的哈希类
  （锚 `_centerCol` / `_bottomRow` / `_rightbarCol`）。静态侧验收 117/117 + 29/0，
  窗口观感已确认（2026-11-07）。详见 STATE.md 的 v1.4.0 delta。
- **v1.3.2 验收通过（2026-10-04，用户确认）**：dsh-cost-meter「费用明细」面板实心可读、弹层不透明
  （docs/DEVELOPMENT.md §5 那两条已改 `[x]`）。当时清单里剩的 9 条已在 2026-11-07 的窗口验收中全部确认。
- 计数基线（2026-12-23 实测）：`smoke-test.mjs` **288** 条、`verify.sh` **83** 项。
  历史值：v1.7.0 为 287 / 82，v1.6.1 为 230 / 69，v1.6.0 为 224 / 63，v1.5.2 为 221 / 62，v1.5.1 为 204 / 42，v1.5.0 为 168 / 36，v1.4.0 为 117 / 29，v1.3.2 为 112 / 27；`verify.sh` 的条数会随 `~/.dsh/logs`
  里存在几个日志文件浮动（每存在一个文件 +2 条），所以以 `grep -c ✓` / `✗` 的实测为准，不要按文档倒推。
- 已知、**未动**的陈旧元数据：`.backup/LAST_BACKUP_TS` 仍写 `20260928-054614`（没反映 2026-10-04 迁前备份）；
  profile 侧 `pnpm-lock.yaml` / `node_modules/.pnpm/lock.yaml` / `.package-map.json` 仍写旧 `link:` 路径
  （故意不手改，见 STATE.md 迁移段）。

# Tokcat — modified fork / 修改分支

> Based on / modified from [handlecusion/tokcat](https://github.com/handlecusion/tokcat), originally by **handlecusion**. This repository is a derivative, not an original project. The source README displays an MIT badge, but the supplied file list has no LICENSE: restore the original MIT LICENSE and copyright notice before redistribution.

## English

A macOS menu-bar dashboard for AI coding token usage and estimated costs. The supplied README describes a native Swift/SwiftUI + AppKit app, with SceneKit for the 3D view. It targets macOS 13+ and describes a universal Apple Silicon/Intel build; this draft does not verify release artifacts for this fork.

### Why use it?

- See recent 30-day stacked token bars and an interactive yearly 3D contribution graph.
- Move between an Overview and client tabs for Claude Code, Codex CLI, Cursor IDE, OpenCode, Gemini CLI, Copilot CLI, Amp, Droid, Hermes, Grok Build, Oh My Pi and Aside when data is available.
- Choose today's tokens, estimated cost, totals, live tokens/min or plan usage for the menu-bar title.
- View live session throughput, streaks and summaries; customize themes and the animated cat or parrot.
- Show supported vendor quota cards when usable local credentials exist. Cursor billed usage is an opt-in vendor fetch, not a local log ledger.

### Screenshots to add

These are capture instructions, not screenshots or verified fork UI. Use synthetic sample data without account identifiers. Paths below refer to the target repository after this README is adopted.

| Placement | What to capture | Target asset |
|---|---|---|
| After the introduction | Menu-bar icon beside today's tokens | `docs/screenshots/menubar-cat2.gif` |
| After the feature list | Same sample period in 2D bars and 3D graph, with readable totals | `docs/screenshots/dashboard-2d.png`, `docs/screenshots/dashboard-3d.png` |
| Before FAQ | Settings showing per-agent visibility and Cursor opt-in, without credentials | `docs/screenshots/settings-agents.png` |

Those paths appear in the input file list; confirm they match this fork before reusing them.

### Installation and first use

**Upstream installation**, copied from the supplied README; this installs upstream Tokcat, not a verified build of this fork:

```sh
brew install --cask handlecusion/tokcat/tokcat
```

The supplied README also links to [upstream releases](https://github.com/handlecusion/tokcat/releases) and describes `Tokcat_<version>_universal.dmg`. Choose an actual published version and follow its instructions. A fork-specific package URL, version and build procedure remain to be supplied by its maintainer. The snapshot does not establish what this fork changes relative to upstream.

1. Open Tokcat from Applications, then click its menu-bar icon.
2. Complete a request in a supported coding client so local session data exists, then use Refresh Now.
3. Select Overview or a client tab and inspect token and estimated-cost views.
4. In Settings, choose the menu-bar title and agent visibility. Enable Cursor usage only if you want its vendor usage fetches.

### FAQ

**Is the cost my invoice?** No. When logs lack costs, a bundled model-price table supplies estimates. Log coverage, pricing and billing windows can differ from an invoice.

**Why is a client missing?** Tabs depend on available supported data. Complete a request and refresh; provide a sanitized description if it still fails.

**Is it entirely offline?** Usage history is primarily collected locally and the README says there is no telemetry or Tokcat account. Updates and vendor quota requests use the network; opt-in Cursor usage also contacts Cursor.

**Can I use macOS 11/12?** The native app described here requires macOS 13+. The supplied README names upstream Tauri-era v0.1.42 for older systems; verify that release's instructions separately.

**Which updates does this fork receive?** Not established by the input. The supplied README describes upstream Sparkle checks at launch and hourly. Confirm a fork's actual update feed and artifacts before publishing download instructions.

### Attribution and license

Original author: **handlecusion**. Upstream: https://github.com/handlecusion/tokcat. This is a modified fork; no fork-specific feature delta or new release is asserted here. MIT is indicated by the README badge, while repository metadata has no license and the supplied file list lacks LICENSE. Restore the original MIT license text and copyright notice; do not replace the original authorship with the fork maintainer's name.

## 中文

**出处：基于原作者 handlecusion 的 [handlecusion/tokcat](https://github.com/handlecusion/tokcat) 修改的 fork，非原创。** 原 README 标注 MIT，但输入文件列表没有 LICENSE，重新分发前需补回原 MIT LICENSE 和版权声明。

Tokcat 是 macOS 菜单栏中的 AI 编程 Token 用量与估算费用看板。输入 README 描述的是 Swift/SwiftUI + AppKit 原生版，3D 视图使用 SceneKit，要求 macOS 13+，并描述了 Apple Silicon/Intel 通用构建；尚未核验本 fork 的安装包。

### 能看什么

- 最近 30 天堆叠 Token 柱状图、全年 3D 贡献图，以及 Overview 和有数据的客户端分页。
- Claude Code、Codex CLI、Cursor IDE 等输入 README 列出的客户端用量；实际显示取决于日志或相应数据源。
- 菜单栏今日 Token、估算费用、累计值、tokens/min 或套餐使用比例。
- Live session、连续使用天数、汇总、主题与猫咪/鹦鹉动画；有可用本地凭据时显示支持的厂商额度卡片。

### 截图安排

简介后放菜单栏动图 `docs/screenshots/menubar-cat2.gif`；功能后放同一演示周期的 `dashboard-2d.png` 和 `dashboard-3d.png`；FAQ 前放 `docs/screenshots/settings-agents.png`，展示客户端可见性与 Cursor 开关。前述 dashboard 文件同在 `docs/screenshots/`。以上路径已在输入列表出现，使用前核对 fork 实际画面，用演示数据遮去账号信息。

### 安装与使用

上方 Homebrew 命令安装的是**上游版本**，不能当成本 fork 的安装方式。[上游 Releases](https://github.com/handlecusion/tokcat/releases) 的通用 DMG 也属于上游。本 fork 的版本号、下载入口、构建步骤及相对上游的修改清单待维护者补充。

安装后从 Applications 打开 Tokcat，点击菜单栏图标；先在支持的客户端完成一次请求，再点 Refresh Now。通过 Overview/客户端分页和 2D/3D 视图查看数据，在 Settings 选择菜单栏内容、客户端可见性；需要 Cursor 厂商用量数据时再开启对应选项。

### 常见问题

**费用等于账单吗？** 不等于。日志无费用时按内置价格表估算，覆盖范围和结算周期可能不同。

**数据为空怎么办？** 确认客户端已产生支持的数据并刷新；反馈时只提供脱敏说明。

**完全离线吗？** README 描述无遥测、无需 Tokcat 账号，但更新、厂商额度查询和主动开启的 Cursor 用量查询需要联网。

**旧 macOS 和更新机制呢？** 本文原生版要求 macOS 13+。输入提到旧系统对应上游 Tauri 时期 v0.1.42，需另核对。输入的启动时/每小时 Sparkle 更新说明不能自动视为 fork 的更新承诺。

### 许可证与出处

MIT badge 不替代许可证正文。本 fork 需补回原作者 handlecusion 的 MIT LICENSE 与版权声明，保留上游链接，不把上游功能列成自己新增的功能。

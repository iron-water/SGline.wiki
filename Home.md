# SGline Wiki

欢迎来到 **SGline** 公开文档。[English](https://github.com/iron-water/SGline/wiki/English) · [GitHub 主仓](https://github.com/iron-water/SGline) · [简体中文 README](https://github.com/iron-water/SGline/blob/main/README.zh-CN.md) · [English README](https://github.com/iron-water/SGline/blob/main/README.md)

**SGline** 是一款本地优先、面向数学公式与手写推导的 Android 笔记原型：

- 固定 **595 × 842 pt 有限 A4 纸面**，笔迹、公式、图形与交互控件共享同一坐标系。
- **AI 直接在纸上动笔**：圈画目标、绿墨短答、长解释与互动内容收进可展开纸缝。
- **本地开放格式**：每页使用只追加的 `SGP v1` 二进制事务日志保存原稿，损坏残尾自动恢复，导出 Markdown / PDF / LaTeX / PNG。
- **离线计算与知识核心**：内嵌 QuickJS-ng 沙箱，纯 JS `harness.js` 与 `starry.js` 在 Android 与桌面工具间共用。

> **当前版本状态（主线 `main@a7bede0`，应用版本 `2.0-prototype`）**
>
> - 应用包名 `sgline.app`，与历史 Flutter 基线（标签 [`v1-flutter`](https://github.com/iron-water/SGline/tree/v1-flutter)，包名 `app.sgline.notes`）互不覆盖，旧笔记暂不自动迁移。
> - 公式引擎已切换为分叉自 [huarangmeng/latex](https://github.com/huarangmeng/latex) `release-1.9.1` 的**纯 Kotlin 实现**（MIT 许可），不再依赖 Rust / RaTeX / 公式 JNI。QuickJS-ng 继续保留 C/JNI。
> - 当前版本已通过 JVM 单测、KaTeX 宽高对照与 Android API 36 `x86_64` 模拟器验证；**真笔延迟、真实手写识别准确率、平板帧率、真实模型联调与长期可靠性仍未测**。
> - 仓库主协议为 [APACHE2.0NC-1.0](https://github.com/iron-water/SGline/blob/main/LICENSE)（Apache 2.0 条款 + 排除 Anthropic 使用）；第三方许可详见 [THIRD-PARTY-NOTICES.md](https://github.com/iron-water/SGline/blob/main/THIRD-PARTY-NOTICES.md)。

## 快速导航

| 主题 | 页面 | 说明 |
| --- | --- | --- |
| 新手体验 | [Getting-Started](https://github.com/iron-water/SGline/wiki/Getting-Started) | 安装、无笔操作、快捷键与主要流程试用 |
| 整体架构 | [Architecture](https://github.com/iron-water/SGline/wiki/Architecture) | 六模块分工、五层页面合成、硬件适配边界 |
| 页面格式 | [SGP-Format](https://github.com/iron-water/SGline/wiki/SGP-Format) | `SGP v1` 追加帧、CRC-32、快照与过滤导出 |
| 公式引擎 | [Formula-Engine](https://github.com/iron-water/SGline/wiki/Formula-Engine) | 纯 Kotlin `huarangmeng/latex` 分叉、子式定位、字体与基准 |
| 笔谈与 Harness | [Pen-Talk-and-Harness](https://github.com/iron-water/SGline/wiki/Pen-Talk-and-Harness) | `session.jsonl` 事件循环、前缀复用、离线回放与热替换 |
| 积木与自制元件 | [Components-and-Custom-Scripts](https://github.com/iron-water/SGline/wiki/Components-and-Custom-Scripts) | 六种积木、七类元件与 QuickJS 脚本契约 |
| 知识与沉淀 | [Starry-Knowledge](https://github.com/iron-water/SGline/wiki/Starry-Knowledge) | 纯 JS `starry.js`、规则式结构、出处校验与倒查定理 |
| 互传、Obsidian 与 MCP | [Transfer-Obsidian-and-MCP](https://github.com/iron-water/SGline/wiki/Transfer-Obsidian-and-MCP) | 局域网配对网页 API、桌面插件骨架、MCP 8 个工具 |
| 构建与验证 | [Build-and-Verify](https://github.com/iron-water/SGline/wiki/Build-and-Verify) | Windows 工具链、模拟器回归、独立校验与字体对照 |
| 排障与边界 | [Troubleshooting-and-Roadmap](https://github.com/iron-water/SGline/wiki/Troubleshooting-and-Roadmap) | 常见问题、已知限制、未测清单与许可说明 |

## 六模块源码入口

| 模块 | 职责 |
| --- | --- |
| [`scene`](https://github.com/iron-water/SGline/tree/main/scene) | 纸面坐标、稳定编号、编辑事务、目标识别与历史 |
| [`store`](https://github.com/iron-water/SGline/tree/main/store) | `.sgp` 追加事务日志、快照 `SGS1` 与残尾恢复 |
| [`math`](https://github.com/iron-water/SGline/tree/main/math) | 纯 Kotlin 公式解析、排版、绘制、子式外框与 UTF-16 源码映射 |
| [`canvas`](https://github.com/iron-water/SGline/tree/main/canvas) | 输入适配、Jetpack Ink、五层合成与离屏快照 |
| [`ai`](https://github.com/iron-water/SGline/tree/main/ai) | QuickJS-ng（C/JNI）、JS `harness.js`、会话日志与 `starry.js` |
| [`app`](https://github.com/iron-water/SGline/tree/main/app) | Compose 界面、笔记生命周期、落纸校验、元件、学习与互传 |

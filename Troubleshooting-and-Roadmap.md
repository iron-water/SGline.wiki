# 排障、待测清单与许可

## 常见排障

### 1. 构建报 Java 版本或找不到 Android SDK
系统默认 `JAVA_HOME` 或 `ANDROID_HOME` 可能指向旧版本 JDK（如 JDK 8）或仅有 ADB 的目录。请先在仓库根执行：

```powershell
. ./scripts/android-env.ps1
```

或显式将 `JAVA_HOME` 指向 JDK 21（如 Android Studio JBR），将 `ANDROID_HOME` 指向完整 Android SDK。

### 2. 仍被提示需要 Rust / Cargo 或 `libsg_math.so`
自 `main@a7bede0` 起，公式引擎已完全切换为纯 Kotlin，不再需要 Rust / Cargo。若遇到旧缓存干扰，请清理旧构建目录并确认工作树已同步到最新 `main`。

### 3. 旧 Flutter 笔记去哪了 / 会不会被覆盖？
- 新版包名为 `sgline.app`，历史 Flutter 版（标签 [`v1-flutter`](https://github.com/iron-water/SGline/tree/v1-flutter)）包名为 `app.sgline.notes`，两者可并存安装，**不会互相覆盖**。
- 旧 Flutter 笔记暂不自动迁移；如需保留旧数据，请在升级或卸载旧版前先自行导出备份。

### 4. 局域网互传网页打不开
- 确认已打开应用内「傳到電腦」面板且未超过 10 分钟或已触发过一次配对（每次开启仅允许配对一次）。
- 仅在可信局域网内使用（明文 HTTP）；模拟器调试必须先执行 `adb forward tcp:0 tcp:<应用显示的端口>` 并访问返回的 `127.0.0.1` 端口。

### 5. 「問 AI」不联网或不识别我写的内容
当前原型内置的是**固定题目离线示例**，用于演示圈画、短答与纸缝流程，并未连接在线大模型或手写识别服务。如需测试自定义工具调用，可在 **AI 設定** 中载入录制的工具响应 JSON。

### 6. 构建警告说明
当前工程在部分环境会出现 SDK XML 版本兼容警告或全局 Gradle 初始化脚本弃用提示，不影响 Debug 构建与测试运行。

## 当前已测 vs 未测清单（诚实边界）

| 项目 | 状态 |
| --- | --- |
| 六模块 JVM 单测（549 项） | 已通过（`main@a7bede0`） |
| 190 条数学样板 & KaTeX 0.16.44 宽高对照（0.05 em 容差） | 190/190 已通过 |
| Android API 36 `x86_64` 仪器测试（43 项）与主流程 | 已通过 |
| 连续 20 次写完强停重开前缀恢复 | 20/20 已通过 |
| 实体 S Pen 笔尖延迟（目标 ≤ 20 ms） | **未测**（待真机） |
| SM-X620 90 Hz 书写与复杂页面帧率 | **未测**（待真机） |
| 真机三行公式推导耗时（目标 ≤ 1 ms） | **未测**（待真机） |
| DeepSeek Flash 真实手写识别与圈对率（目标 ≥ 90%） | **未测**（待真实样本与密钥） |
| 真实文章/对话沉淀 vs 直读原始记录对比 | **未测**（待真实语料） |
| 实体局域网、正式 Obsidian 宿主与一周连续耐久 | **未测** |

## 开源协议与第三方许可

- **SGline 自有代码**：[APACHE2.0NC-1.0](https://github.com/iron-water/SGline/blob/main/LICENSE)（Apache 2.0 条款 + 排除 Anthropic 使用：[tacticodotai/apache2.0nc](https://github.com/tacticodotai/apache2.0nc)）。
- **第三方组件**：保留各自原许可证，完整清单见 [THIRD-PARTY-NOTICES.md](https://github.com/iron-water/SGline/blob/main/THIRD-PARTY-NOTICES.md)——包括 `huarangmeng/latex` 1.9.1（MIT）、QuickJS-ng（MIT）及 KaTeX 0.16.44 字体（SIL OFL 1.1 / MIT）。

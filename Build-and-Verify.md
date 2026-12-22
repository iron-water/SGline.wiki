# 构建与验证

全部命令在仓库根目录的 **PowerShell 7** 下执行。

## 环境要求（Windows）

- PowerShell 7
- **JDK 21**（优先使用 Android Studio 自带 JBR；避免指向旧版 JDK 8）
- **Android SDK 36**（含 `platform-tools`、`emulator`、API 36 `x86_64` AVD）
- **NDK `27.0.12077973`** + **CMake `3.22.1`**（**仅用于编译 QuickJS-ng**；公式引擎已为纯 Kotlin，**不再需要 Rust / Cargo**）
- Python 3.10+、Node.js 20+

`scripts/android-env.ps1` 会优先自动选择 Android Studio JBR 与当前用户目录下的 Android SDK；如安装在其他路径，请先设置 `JAVA_HOME` 与 `ANDROID_HOME`。

## 构建与安装 Debug APK

```powershell
. ./scripts/android-env.ps1
./gradlew.bat --no-daemon :app:assembleDebug
adb install -r -t app/build/android/outputs/apk/debug/app-debug.apk
adb shell am start -n sgline.app/.MainActivity
```

应用 `minSdk = 28`、`compileSdk = 36`、包名 `sgline.app`（`2.0-prototype`）。

## 离线测试与模拟器验收

首次检出且需要离线重跑前，请先在联网环境缓存 Gradle 依赖：

```powershell
. ./scripts/android-env.ps1
./gradlew.bat --no-daemon testDebugUnitTest :scene:test :store:test assembleDebugAndroidTest
```

查看本机 AVD 并执行完整回归 + 独立校验：

```powershell
emulator -list-avds
pwsh -NoProfile -File scripts/test-offline.ps1 -Avd '<avd-name>' -Output out/verification
python scripts/verify-run.py out/verification app/build/android/outputs/apk/debug/app-debug.apk
```

- 省略 `-Avd` 时仅跑宿主测试并编译仪器测试 APK。
- 传入 `-Avd` 时会在只读模拟器覆盖层上运行仪器测试、界面主流程、配对互传以及连续 20 次「写完一笔即强停重开」恢复检查；每轮请使用新的输出目录。
- 验证器会核对 APK 摘要、仪器输出、页面日志、互传下载文件、操作记录和强停前缀一致性。

## 单项工具校验

```powershell
# 公式模块 JVM 回归与 190 样板（含 benchmark 与原始采样输出）
./gradlew.bat --offline --no-daemon :math:testDebugUnitTest :math:assembleDebugAndroidTest

# 校验 19 个内置 KaTeX 字体与 FontData.kt 度量表
python tools/math-fonts/generate.py <katex-package> --check

# Starry 纯 JS 回归（39 条）
node tools/starry/test.js

# Obsidian 插件骨架语法、构建、冒烟与 10 页模拟
node tools/obsidian/test/run.js
node tools/obsidian/scripts/check.mjs
node tools/obsidian/scripts/build.mjs
node tools/obsidian/scripts/smoke.mjs
node tools/obsidian/scripts/simulate-10-pages.mjs
```

`tools/layout_compare/` 支持使用本机浏览器和官方 KaTeX 包做等字号排版对照，详见 [`tools/layout_compare/README.md`](https://github.com/iron-water/SGline/blob/main/tools/layout_compare/README.md)。

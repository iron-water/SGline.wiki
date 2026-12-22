# SGline Wiki (English)

[中文首页](https://github.com/iron-water/SGline/wiki/Home) · [Repository](https://github.com/iron-water/SGline) · [README](https://github.com/iron-water/SGline/blob/main/README.md)

**SGline** is a local-first Android mathematics notebook prototype built with Kotlin, Jetpack Compose, and Jetpack Ink. Every page is a fixed **595 × 842 pt A4 sheet** where handwriting, LaTeX formulas, plots, diagrams, and interactive controls share one coordinate system.

## Current status (`main@a7bede0`, version `2.0-prototype`)

- **App ID**: `sgline.app` (installs side by side with the legacy Flutter tag [`v1-flutter`](https://github.com/iron-water/SGline/tree/v1-flutter) whose ID is `app.sgline.notes`; old Flutter notebooks are not auto-migrated).
- **Formula engine**: Pure Kotlin fork of [huarangmeng/latex](https://github.com/huarangmeng/latex) `release-1.9.1` (`d13302c37551d374fbc559cd20149c5ad876fab1`, MIT), painting directly to Android Canvas. No Rust, RaTeX, or formula JNI remains. QuickJS-ng retains its C/JNI bridge.
- **Verification scope**: Verified on JVM unit tests, KaTeX 0.16.44 outer-box comparison, and Android API 36 `x86_64` emulator instrumentation + UI + 20× force-stop recovery. **Physical S Pen latency, real handwriting recognition accuracy, live model calls, tablet frame rates, and long-term durability are untested.**
- **License**: Root repository uses [APACHE2.0NC-1.0](https://github.com/iron-water/SGline/blob/main/LICENSE) (Apache 2.0 terms with an Anthropic exclusion). Upstream MIT and font licenses remain listed in [THIRD-PARTY-NOTICES.md](https://github.com/iron-water/SGline/blob/main/THIRD-PARTY-NOTICES.md).

## Quick build on Windows

```powershell
. ./scripts/android-env.ps1
./gradlew.bat --no-daemon :app:assembleDebug
adb install -r -t app/build/android/outputs/apk/debug/app-debug.apk
adb shell am start -n sgline.app/.MainActivity
```

Required tools: PowerShell 7, JDK 21, Android SDK 36, NDK `27.0.12077973`, CMake `3.22.1` (for QuickJS-ng only), Python 3.10+, and Node.js 20+.

## Offline verification

```powershell
pwsh -NoProfile -File scripts/test-offline.ps1 -Avd '<avd-name>' -Output out/verification
python scripts/verify-run.py out/verification app/build/android/outputs/apk/debug/app-debug.apk
```

## Wiki pages (primarily Chinese)

- [Getting-Started](https://github.com/iron-water/SGline/wiki/Getting-Started) — Trying the prototype without a stylus
- [Architecture](https://github.com/iron-water/SGline/wiki/Architecture) — Six modules, five rendering layers, hardware isolation
- [SGP-Format](https://github.com/iron-water/SGline/wiki/SGP-Format) — Append-only `SGP v1` binary log & `SGS1` snapshots
- [Formula-Engine](https://github.com/iron-water/SGline/wiki/Formula-Engine) — Pure Kotlin fork, subexpression boxes, benchmarks
- [Pen-Talk-and-Harness](https://github.com/iron-water/SGline/wiki/Pen-Talk-and-Harness) — JS harness event loop & prefix-preserving session log
- [Components-and-Custom-Scripts](https://github.com/iron-water/SGline/wiki/Components-and-Custom-Scripts) — Six primitives, seven widgets, QuickJS sandbox
- [Starry-Knowledge](https://github.com/iron-water/SGline/wiki/Starry-Knowledge) — Pure JS append-only knowledge replay core
- [Transfer-Obsidian-and-MCP](https://github.com/iron-water/SGline/wiki/Transfer-Obsidian-and-MCP) — Paired LAN transfer, Obsidian plugin prototype, MCP server
- [Build-and-Verify](https://github.com/iron-water/SGline/wiki/Build-and-Verify) — Toolchains, Gradle & emulator workflows
- [Troubleshooting-and-Roadmap](https://github.com/iron-water/SGline/wiki/Troubleshooting-and-Roadmap) — Common issues, limits, and untested checklist

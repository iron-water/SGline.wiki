# 纯 Kotlin 公式引擎

完整模块文档见主仓 [`math/README.md`](https://github.com/iron-water/SGline/blob/main/math/README.md)。

自 `main@a7bede0` 起，SGline 的公式引擎已改为**纯 Kotlin 实现**，分叉自 [huarangmeng/latex](https://github.com/huarangmeng/latex) `release-1.9.1`（提交 `d13302c37551d374fbc559cd20149c5ad876fab1`，MIT 许可 `Copyright (c) 2026 huarangmeng`）。原 RaTeX、Rust、Cargo、公式 JNI、`SGM1` 缓冲与 `libsg_math.so` 已移除；QuickJS-ng 保留原有的 C/JNI。

## 裁剪与适配

- 仅保留上游 `base`、`parser`、`renderer` 核心源码，适配至本仓现行工具栈（AGP `8.11.1` / Kotlin `2.2.20` / `compileSdk = 36`）。
- 移除上游 `composeApp`、`androidapp`、`latex-preview`、`latex-benchmark`、`iosApp`、OpenType 及其他无关平台模块。
- 使用 19 个官方 KaTeX `0.16.44` TrueType 字体（字节级校验一致）及由 [`tools/math-fonts`](https://github.com/iron-water/SGline/blob/main/tools/math-fonts/README.md) 生成的 `FontData.kt`；缺失字符使用 Android 系统字体测量回退。

## 对外 API（`sgline.math`）

- `FormulaEngine(context)`（JVM 测试可用无参 `FormulaEngine()`）
  - `layout(latex: String, size: Float): Formula`：单次完成解析与 display-style 排版。
  - `stream(size: Float, lineGapEm: Float = .2f): FormulaStream`：支持独立多行流式排版与增量复用。
- `Formula`
  - `width`、`height`：页面单位（pt）。
  - `parts: Map<String, sgline.scene.Box>`：相对公式左上角的外框。
  - `sourceRanges: Map<String, SourceRange>`：与 `parts` 同键，记录原文 **UTF-16 半开区间**（`start`, `endExclusive`）。
  - `draw(canvas, x, y, color)`：普通墨水随传入 `color`，显式 TeX 颜色保留原值。

## 子项定位与缓存模型

- 自动分配顺序键 `n1`、`n2`…，并映射语义角色：`num`、`den`、`radicand`、`index`、`sup`、`sub`、大算子 `upper` / `lower`、矩阵与交换图 `r1c1` 等（重复角色附加数字后缀，如 `den2`）。
- 支持 `\htmlId{key}{...}` 显式命名（ASCII 字母或下划线开头，总长至多 255）；碰撞时显式键优先。
- **一次排版、多处共用**：归一化 em 布局按 LaTeX 源码缓存（估算容量上限 4 MiB），改字号仅缩放复用已准备字形；**绘制、命中测试、高亮与 AI 圈画共用同一份位置数据**。
- **流式增量**：未变化的行保留已排结果；`allowIncompleteLastLine = true` 时，末行未写完仍保留已渲染前缀并返回 `pendingTail`。

## 已验证结果与计时基准（`main@a7bede0`）

- **回归与对照**：JVM `math` 206 项通过；190 条人工编选数学样板全部通过原文范围与子项定位检查；与官方 KaTeX `0.16.44`（44 px 等字号）对比外框宽高（各 `0.05 em` 容差），**190/190 通过**（最大宽差 `0.0313 em`，最大高差 `0.0429 em`）。注意：宽高对照不等于逐像素一致或真实识别正确率。
- **三行推导基准**（每组预热 50 次、采样 1,000 次，单位 ms）：

| 环境与计时范围 | 中位数 | P95 |
| --- | ---: | ---: |
| 历史 RaTeX 宿主参考（`713eb54`） | 0.2111 | 0.2936 |
| Kotlin JVM（JDK 21.0.10）纯布局 | **0.1248** | 0.4040 |
| Kotlin JVM 缓存取框 | 0.0010 | 0.0051 |
| API 36 模拟器 ART `speed` 纯布局 | 0.1330 | 5.0110 |
| 同包冷布局 + 路径与 Canvas 绘制 | 1.3482 | 7.3062 |
| 同包缓存 + 绘制 | 0.6842 | 4.7672 |
| 最终 Debug 仪器包纯布局 | 11.2451 | 59.6093 |

> 真机（SM-X620）三行推导耗时**未测**，不得由桌面或模拟器数值直接换算。

- **字体校验与对照工具**：
  - `python tools/math-fonts/generate.py <katex-package> --check`（校验 19 字体摘要与度量表）
  - 详见 [`tools/layout_compare/README.md`](https://github.com/iron-water/SGline/blob/main/tools/layout_compare/README.md)（本地浏览器 + 官方 KaTeX 对照）。

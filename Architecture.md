# 架构与模块

SGline 将「书写可靠性与本地文件」同「AI 编排与界面」严格分层，确保 AI、沉淀或同步出现任何问题都不会影响书写和存档。

## 六个模块

| 模块 | 依赖定位 | 核心职责 |
| --- | --- | --- |
| [`scene`](https://github.com/iron-water/SGline/tree/main/scene) | 基础几何与模型 | 595 × 842 pt 页面坐标、稳定编号（`L17`、`F4`、`C1` 等）、编辑事务、目标指向判定与历史状态 |
| [`store`](https://github.com/iron-water/SGline/tree/main/store) | 本地持久化 | 追加式 `SGP v1` 页面日志（`PageLog` / `PageCodec`）、`SGS1` 快照发布与损尾恢复 |
| [`math`](https://github.com/iron-water/SGline/tree/main/math) | 公式排版与渲染 | 分叉自 `huarangmeng/latex` `release-1.9.1` 的纯 Kotlin 排版器、单次缓存、子式外框、UTF-16 源码范围与 Android Canvas 绘制 |
| [`canvas`](https://github.com/iron-water/SGline/tree/main/canvas) | 书写与合成 | 输入适配层（鼠标/触控/手写笔统一封装）、Jetpack Ink 湿墨层、五层合成、离屏分块与快照 |
| [`ai`](https://github.com/iron-water/SGline/tree/main/ai) | 沙箱与规则核心 | QuickJS-ng（C/JNI）、纯 JS `harness.js`、会话日志 `session.jsonl`、离线回放与纯 JS `starry.js` |
| [`app`](https://github.com/iron-water/SGline/tree/main/app) | 组合根与 UI | Jetpack Compose 界面、书架与笔记生命周期、落纸校验与幂等调度、互动元件、学习视图、导出与局域网互传 |

硬规则：`ai` 模块只产生操作描述，不直接修改画布；所有 AI 操作经过 `app` 校验目标与存储幂等后才形成页面 `Edit` 落盘。

## 五层页面渲染模型

五层共用同一 **595 × 842 pt** 有限 A4 页面坐标系，缩放与变换矩阵统一：

1. **正在写的笔迹（最上层）**：Jetpack Ink 低延迟湿墨通道，不等待其他层。
2. **已写完的笔迹**：用户笔迹与 AI 圈画（AI 几何圈画保留采样点，避免小椭圆被过度平滑收缩），分块缓存。
3. **物件层**：排版公式、文字、图形、图片与控件；非操作态尽量休眠为静态绘制。
4. **荧光笔层**：半透明渲染，不遮挡文字与公式。
5. **纸张层（最底层）**：固定 A4 纸面（点阵 / 横线 / 方格）。

因此，用户与 AI 都可以直接在排版公式和回答上圈画，不会出现笔迹被压在公式底下的问题。

## 硬件耦合隔离

为了在无真机阶段先行开发并方便日后接入平板（如 Samsung SM-X620 / S Pen）：

- 压力、倾斜、侧键、悬空、防误触及低延迟参数集中在输入与渲染适配层。
- 缺少压力或倾斜值时使用默认值；无侧键/悬空时由 `F2`、工具条和菜单提供等价入口。
- 更换或校准真机参数时，无需修改 `scene`、`store`、`math`、`ai` 的数据格式与核心协议。

## 不可违背的工程规则

- **书写永远优先**：AI、知识沉淀、局域网互传或同步异常不得阻塞书写与存盘。
- **原始数据只追加**：`.sgp` 页面日志、`session.jsonl` 与 Starry 原始/操作记录均只增不改。
- **前缀不可变**：已发给模型的消息不原地修改，仅在末尾追加或整段 `rebase`。
- **背面严格隔离**：`side = BACK` 的草稿不导出、不发送给模型、不进入沉淀。
- **默认被动触发**：未点击「問」不发送请求，除非用户显式开启主动模式。
- **知识有出处可撤回**：AI 写入知识库的每一句必须绑定原文 `src`，且与用户行为/掌握依据严格分离。
- **视觉克制**：UI 仅黑白灰，彩色属于墨水，绿色仅属 AI，红色表示做错过。

# Starry 知识核心（纯 JS）

完整协议见主仓 [`ai/src/main/assets/starry/PROTOCOL.md`](https://github.com/iron-water/SGline/blob/main/ai/src/main/assets/starry/PROTOCOL.md) 与 [`tools/starry/README.md`](https://github.com/iron-water/SGline/blob/main/tools/starry/README.md)。

`starry.js` 是**无界面、零宿主依赖的纯 JS 核心**，同时运行在 SGline 的 QuickJS-ng、Obsidian 桌面插件、MCP 服务与 Node 测试中，不读文件、不联网、不依赖系统时钟。

## 核心模型

```text
原始记录（raw-<device>.jsonl，只增不改）
  + 操作记录（ops-<device>.jsonl，只追加，可撤回）
  → Starry.rebuild()  确定性重算出知识
  → Starry.ways()     给定目标与已知条件倒查定理与所缺条件
  → Starry.remember() 提取当前节点的条件、前置与证据供 AI 参考
```

每条操作带永久唯一 `id` 与 Lamport 逻辑时钟 `(t, d, id)`，按升序折叠：顺序无关、重复送达幂等、多设备离线合并结果一致。

## 三条硬校验原则

1. **命题必须写全条件**：`proposition` 必须包含 `conds`（数组，公理可为空）和 `concl`。
2. **关系必须有明确类型与理由**：仅允许 `def`、`cond`、`proof`、`case`、`counter`、`equiv` 六种关系，必须附 `why` 与 `src`，拒绝笼统的「相关」。
3. **整批检查后才写入**：AI 产出的操作批必须先通过 `Starry.check(batch, { raw, base })`。

## 节点、出处与推翻留痕

- 五类节点：`concept`、`proposition`、`method`、`question`、`chapter`。
- 节点与说法（`claim`）均强制绑定非空 `src`，并拒绝引用 `side = "back"` 的背面记录。
- `by: "ai"` 的说法标记 `fact: false`，**AI 的说法不自动成为事实**；`fixes` 字段用于推翻旧说法，旧条目保留为 `status: "void"` 并指向新条目（`remember` 会过滤作废项）。

## 离线测试与回放 CLI

无需第三方依赖（Node ≥ 20）：

```powershell
node tools/starry/test.js
node tools/starry/replay.js --ops ai/src/main/assets/starry/samples/calc.ops.json --raw ai/src/main/assets/starry/samples/calc.raw.json --ways p-int --known c-cont
```

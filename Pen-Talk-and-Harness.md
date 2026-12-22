# 笔谈与 AI Harness

完整协议见主仓 [`ai/src/main/assets/harness/PROTOCOL.md`](https://github.com/iron-water/SGline/blob/main/ai/src/main/assets/harness/PROTOCOL.md)。

## 核心思想

整个 AI 笔谈循环是一个**纯 JS 状态机函数**（`harness.js`）：输入当前状态、新事件与配置，输出新状态和要执行的 `effects`。它本身不绘图、不联网、不等待，实际执行由 Kotlin 宿主负责，这样即可通过事件日志完整恢复，也能用录制响应离线回放测试。

> **原型边界说明**：当前 Android 应用内默认提供**离线示例**（固定题目演示圈画、绿墨短答和纸缝长答）以及**载入本地录制工具响应**的能力；尚未接入在线模型服务或真实手写识别。

## 一次问答的事件流

```text
ink     { strokes, lines, context }          # 记录新笔迹与正面编号快照
ask     { verb, target, context, crop }      # 用户点击「問」或按 Ctrl+Enter
→ model { id, page, generation, messages, tools }
call    { req, id, name, arguments }         # 模型工具调用（支持坏参数容错）
→ apply { req, id, page, name, arguments }   # 落纸操作（或 script / query）
result  { req, id, ok, error? }              # 落纸成功/失败回执
end     { req, tokens, cachedTokens }        # 回合正常结束（断流用 error）
```

## 关键不变量

- **前缀不可变**：已发给模型的消息永不修改，新笔迹、擦除、移动与设置变化一律追加为新事件。超过 60,000 token 后在一轮收尾时开启新的 `generation`，旧段仍保留在 `session.jsonl`。
- **只追加会话日志与恢复**：`session.jsonl` 记录事件与状态变更，每 200 条或切换配置/reducer 时刷新 `session.snapshot.json`。重开时先 `event("restart")`，仅重发尚未收到回执的 `apply`。
- **脚本原子批处理**：模型 `run` 脚本产生的多个 `apply` 共用同一个 `batch` ID，宿主先整批校验并组成一条纸面 `Edit` 一次持久化，再逐项回执；异常则丢弃并最多重试一次。
- **背面严格隔离**：`Session` 拒绝显式标注 `side: "back"`、`face: "back"` 或 `back: true` 的事件与页面输入。
- **默认被动模式**：未点击「問」不发送请求。主动模式通过 `configure(auto, every, talk)` 开启：`every` 范围 `20..200` 笔，`talk` 支持 `quiet` / `normal` / `always`（主动最多 2 轮，手问最多 6 轮）。

## `harness.js` 热替换次序

1. 当前课程目录的 `harness/harness.js`
2. 全局 `filesDir/harness/harness.js`
3. 应用内置 `harness.js`

替换文件必须是接收 `{state, event, config, tools}`、返回 `{state, effects}` 的纯函数表达式。遇到语法、运行或协议错误时自动回退至内置版本，绝不阻断书写。

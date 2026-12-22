# 互传、Obsidian 插件与 MCP 服务

SGline 可独立离线使用，以下三套连接方式均为可选，且均只面向**可信局域网 / 本机**，不经云端。

## 1. 局域网配对网页（G-lan）

协议详情见 [`app/src/main/kotlin/sgline/app/transfer/PROTOCOL.md`](https://github.com/iron-water/SGline/blob/main/app/src/main/kotlin/sgline/app/transfer/PROTOCOL.md)。

点击应用内 **傳到電腦** 启动临时 HTTP 服务（使用明文 HTTP，仅限可信局域网，用完关闭面板）。每次开启只允许一个客户端配对一次，6 位配对码（保留前导零）与令牌最长有效 **10 分钟**：

| 方法与路径 | 用途 |
| --- | --- |
| `POST /api/pair` | 提交 `{"code":"012345"}`，返回 `{"token":"...","expiresIn":600}` |
| `POST /api/upload` | `Bearer <token>` 上传 `text/plain`（≤ 256 KiB）或图片/PDF（≤ 16 MiB）；`X-SGline-Pin: true` 钉成题目 |
| `GET /api/download?type=md` | 下载当前正面公开导出（`png`、`pdf`、`md` 或 `tex`，≤ 32 MiB） |
| `DELETE /api/pair` | 撤销配对并使本轮配对码失效 |

- 在模拟器调试时先做端口转发：
  ```powershell
  adb forward tcp:0 tcp:<应用显示的端口>
  ```
  再用电脑浏览器打开返回的 `http://127.0.0.1:<转发端口>/`。
- 服务不暴露笔记库目录、原始日志或背面草稿。

## 2. Obsidian 桌面插件原型（`tools/obsidian`）

详情见 [`tools/obsidian/README.md`](https://github.com/iron-water/SGline/blob/main/tools/obsidian/README.md) 与 [`PROTOCOL.md`](https://github.com/iron-water/SGline/blob/main/tools/obsidian/PROTOCOL.md)。纯 Node/JS，零第三方依赖：

- **方向**：平板主动连向电脑桌面插件（默认端口 `47823`，6 位配对码），增量比对清单并仅传输缺失/变化的正面公开页文件；删除仅移至 `SGline/.trash/`。
- **能力**：文章指纹（NFKC + SHA-256，改名/移动仍定位）、复用 `harness.js` 的侧栏问答面板（需用户自填本地模型网关才会出回答）、排队「接著寫」文字送回平板，以及将 `starry.js` 重算出的主题 Markdown（带双链、`sgline: generated` 标记，不覆盖手写笔记）写回 `<vault>/SGline/topics/`。

构建与离线验证：

```powershell
node tools/obsidian/test/run.js
node tools/obsidian/scripts/check.mjs
node tools/obsidian/scripts/build.mjs
node tools/obsidian/scripts/smoke.mjs
node tools/obsidian/scripts/simulate-10-pages.mjs
```

安装：将打包产物 `tools/obsidian/dist/sgline/` 复制至 `<vault>/.obsidian/plugins/sgline/`，在 Obsidian 第三方插件设置中启用 **SGline**。

## 3. MCP 服务（`tools/mcp/server.js`）

详情见 [`tools/mcp/README.md`](https://github.com/iron-water/SGline/blob/main/tools/mcp/README.md)。零第三方依赖（Node ≥ 20，stdio JSON-RPC）：

```json
{
  "mcpServers": {
    "sgline": { "command": "node", "args": ["tools/mcp/server.js"] }
  }
}
```

提供 **8 个工具**（仅限本机/局域网 HTTP，令牌仅驻留内存不落盘、不回显）：

- 配对互传（5 个）：`sgline_pair`、`sgline_status`、`sgline_write`、`sgline_fetch`、`sgline_unpair`
- 只读 Starry 重算（3 个）：`starry_rebuild`、`starry_ways`、`starry_remember`

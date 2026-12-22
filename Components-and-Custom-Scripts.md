# 六种积木与自制元件

完整脚本协议见主仓 [`app/src/main/kotlin/sgline/app/custom/PROTOCOL.md`](https://github.com/iron-water/SGline/blob/main/app/src/main/kotlin/sgline/app/custom/PROTOCOL.md)。

## 六种积木

所有互动对象均由六种基础积木组合而成，共用同一页面坐标系，上面可以直接书写：

| `type` | 说明与关键字段 |
| --- | --- |
| `ink` | `points` 单点或折线 |
| `text` | 短句 `text` 或 `latex`（有公式时经纯 Kotlin 公式引擎排版，`text` 作纯文字退化） |
| `shape` | `rect`、`ellipse`、`point`、`node`、`axes`、`line`、`polyline`，可带 `label` |
| `link` | 节点连线与 `points`，默认 `arrow: true` |
| `image` | 本地预备图片 `asset` 文件名，可带 `label` |
| `control` | `choice` / `fold`（布尔 `value`）、`fill`（字符串 `value`）、`slider`（`value`/`min`/`max`/`step`）、`button` |

## 七类内置/扩展元件

通过「插入」菜单创建：**选择题**、**填空题**、**分步提示**、**函数图**（配滑块）、**几何图**、**思维导图**，以及 **QuickJS 自制元件**。

每个部件由「对象 ID + 积木 ID」构成稳定编号（例如 `C1.next`），导出 Markdown 时退化为可读文本、公式与当前控件值。

## QuickJS 自制元件契约

- 纸面对象 `body` 为包含 `title`、`code`、`state` 的 JSON。
- `code` 可读取 `state`、`event` 与 `size`（`width`/`height`，单位 pt），返回积木数组或 `{blocks, state}`：

```js
const n = state.n ?? 0;
if (event?.id === 'next') state.n = n + 1;
return [
  { id: 'readout', type: 'text', box: [12, 8, 200, 24], text: `計數 ${state.n ?? n}` },
  { id: 'next', type: 'control', kind: 'button', box: [12, 40, 84, 30], label: '加一' },
];
```

- 首次显示、重开与导出时 `event` 为 `null`，脚本须仅根据已有 `state` 还原画面。
- 交互事件包括 `tap`（按钮/选项/折叠）、`drag`（滑块，含 `fromX`/`fromY`）与 `fill`（提交填空文本）。
- **沙箱隔离**：每次操作开启全新 QuickJS 引擎，共享 **200 ms、16 MiB** 上限，不联网、不读文件、不访问时钟。
- 留下的正面元件可存入元件库复用（内置 `counter` 示例）。

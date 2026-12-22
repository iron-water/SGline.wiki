# SGP v1 页面格式

完整规范见主仓 [`store/FORMAT.md`](https://github.com/iron-water/SGline/blob/main/store/FORMAT.md)。本页为速查版。

每页原稿保存在 `pages/NNN.sgp`，采用**只追加（append-only）**的二进制事务日志。一帧对应一次完整 `Edit`；擦除、替换、撤销与倒带后的编辑均追加新帧，按顺序回放即得当前页面。

## 文件头与帧结构

- 文件头：8 字节固定签名 `53 47 50 31 0D 0A 1A 0A`（`SGP1\r\n\x1a\n`）。空文件表示空页。
- 数值字节序：固定宽度整数与浮点全部为**小端（little-endian）**。
- 每一帧按顺序组成：

| 顺序 | 类型 | 含义 |
| --- | --- | --- |
| 1 | `u32` | 负载长度 `n`（`1 .. 67,108,864`） |
| 2 | `u32` | `n XOR 0xffffffff` |
| 3 | `n` 字节 | `Edit` 二进制负载 |
| 4 | `u32` | 仅对负载计算的 CRC-32/ISO-HDLC |

## 崩溃残尾恢复

- 首次落盘若仅写入签名严格前缀，应用将文件恢复为空页。
- 尾帧遇到短帧头、长度越界或尾帧 CRC 不匹配时，应用将文件截断至该帧起点并同步磁盘，前面所有完整帧保留。
- 未知签名、非末帧 CRC 错误、长度校验失败或可过 CRC 但解码失败的负载会报错并保留原文件。
- 外部工具只读打开时可报告残尾并读取完整前缀。

## 负载与点差分编码

- `Edit`: `action:string`, `time:i64`, `put:vector<Item>`, `remove:vector<string>`, `answer:optional<QA>`。
- `Item`：`tag:u8`（`1` 笔迹，`2` 对象）、`id`、`author`（`0` USER / `1` AI）、`side`（`0` FRONT / `1` BACK）、`qa`、`kept:bool`，后接主体。
- `Point`：`x`、`y`、`pressure`、`tilt` 四个 `f32` 采用**原始 binary32 位模式 XOR 差分**后写为 `varuint`（**无量化损失**）；`ms` 先做 32 位二补数差分再 ZigZag 编码为 `varuint`。
- 公开导出过滤：原稿保留背面草稿与临时回答；对外 JSON / Markdown / PDF 仅导出当前场景中 `side = FRONT` 且 `kept = true` 的项。

## 本地快照 `SGS1`

- 位于原稿旁 `NNN.sgp.snapshot`，签名为 `SGS1\r\n\x1a\n`，包含 `logEnd:i64`、`logDigest`（`[0, logEnd)` 的 SHA-256）、`items` 与 `answers`。
- 仅在摘要匹配且偏移落在合法帧边界时启用，再从 `logEnd` 回放后续增量帧；损坏或不匹配时直接从原稿重建。写入采用同目录临时文件同步后原子替换。

## 配套命令行工具

- [`tools/sgp`](https://github.com/iron-water/SGline/blob/main/tools/sgp/README.md)：读取与导出 SGP 文件为 JSON / 检查帧结构。
- [`tools/checks`](https://github.com/iron-water/SGline/blob/main/tools/checks/README.md)：独立解码与严格一致性校验器（`scripts/verify-run.py` 调用）。

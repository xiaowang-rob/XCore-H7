# 嘉立创 EDA 控制环境验证

测试环境为项目工作区内的 Codex 会话，记录日期为 2026-12-02。

| 验证项 | 结果 |
|---|---|
| CLI | 系统 PATH 可调用 `easyeda`，报告 `easyeda-agent v1.21.0`。 |
| 扩展包 | 安装目录中存在 `easyeda-agent-connector.eext`。该文件仅证明本机有安装包。 |
| CLI 离线 API | `easyeda actions` 返回 203 个条目；`easyeda api search getCurrentProject` 和 `getCurrentDocumentInfo` 返回项目及文档 API 定义。 |
| JLC MCP 进程 | `@jlcextention/mcp-server` 包版本 1.4.0，stdio 握手报告 `jlceda` 1.0.0，`tools/list` 返回 59 个工具。只读 `pcb_bridge_status` 返回 Bridge 未就绪。 |
| CLI Agent 在线路径 | `easyeda health` 对 127.0.0.1:60832–60841 的连接被沙箱拒绝。独立测试 daemon 在备用端口也收到 `listen tcp … socket: operation not permitted`。 |
| MCP Bridge 在线路径 | 直接验证 127.0.0.1:49620 同样被拒绝。因此无法判断宿主中的实际服务、扩展版本或编辑器窗口连接状态。 |
| 编辑器往返 | 未验证。尚未从 EDA 窗口读回项目或文档身份。 |

## 联动复验

在允许本机回环的宿主终端执行，选与编辑器中实际启用的扩展对应的一条链路：

1. EasyEDA Agent 路径在专用本机终端运行 `easyeda daemon start`（已有 daemon 时用现有实例），在 EasyEDA Pro 的扩展管理中启用对应 connector，再检查 `easyeda health`。
2. JLC MCP 路径运行 JLC MCP 安装目录的 `npm run start:bridge`，由匹配的 Run API Gateway 扩展连 Bridge，并检查只读 `pcb_bridge_status`。
3. 打开空白测试工程，使用 `easyeda project info` 和 `easyeda project doc`，或所选 MCP 的对应只读工具，比较窗口显示的工程、当前文档及回读结果。编辑器往返需要真实窗口回读才能通过。

本轮仅完成控制环境验证和目录准备。扩展管理与 API 调用方式见 [嘉立创 EDA 专业版说明](https://prodocs.lceda.cn/cn/api/user-guide/using-extension.html)。

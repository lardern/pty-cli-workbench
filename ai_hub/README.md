# AI-HUB 兼容宿主（实验性）

让**现有 AI-HUB App 不加修改**连接当前工作台。宿主插件源码默认取相邻目录：

```text
ai-projects/
├── pty-cli-workbench/
└── dsh-mobile-plugin/
```

DSH 在这里只承担 Cordis、配对、E2EE、局域网和 AI-HUB 中转的运行容器；实际对话仍由工作台的 Claude PTY、Codex app-server 和 Antigravity ACP 驱动。不会为接入修改模型请求头，也不会把工作台主令牌交给手机。

## 启动

要求：Node.js、pnpm，以及本目录默认使用的 `dsh-mobile-plugin` 工作区。插件当前兼容基线为 0.5.178，DSH 为 0.2.2-rc.5。

```bash
./ai_hub/start.sh
```

启动脚本会：

- 将 DSH 数据隔离到 `.run/ai-hub/dsh/`，不读取或覆盖正常 DSH 用户配置；
- 安装锁定依赖；
- 默认与原插件一致（`CWB_AI_HUB_OFFLINE=0`），允许 MQTT、Cloudflare 等原始线路按插件默认行为启动；需要限制时显式使用 `--offline`；
- 将宿主日志写到 `.run/ai-hub/host.log`。

启动后可直接进入工作台的 **设置 → AI-HUB**：查看宿主状态、启动/停止宿主，并在同一页面使用配对面板。远程 PWA 不开放这些本机管理操作。

也可以单独打开：

```text
http://127.0.0.1:3080/api/relay/panel
```

在面板中开启远程入口并生成配对码，再用现有 AI-HUB App 扫码。只有本机面板可以执行这一步。若之后明确需要 AI-HUB 公网中转或其他外部线路，可使用下面的全线路入口，并在面板中配置对应服务；不要仅为了配对关闭离线保护。

## 全部连接方式

桥接没有重写传输层，原插件的线路全部保留在宿主和内嵌面板中：

| 线路 | 用途与配置 |
| --- | --- |
| 局域网 IPv4 / IPv6 | 同一网络直连，当前已完成真实 App 验证 |
| AI-HUB relay | 面板中配置中转地址，适合异地自动回连 |
| Tailcat | 插件原有的直连隧道，可在面板管理 |
| P2P | 局域网/P2P 直连与回退，由原插件自动协商 |
| MQTT | 原插件的自动档队尾保底线路；默认启动后已确认宿主连接成功 |
| Cloudflare 快速/命名隧道 | 快速隧道或用户自己账号下的固定域名；快速隧道公网 health 已实测 200 |
| ZeroNews | 使用对应官方客户端和面板配置 |
| FRP / 自定义 TCP | 用户自己的穿透服务或固定直连地址 |
| Tailscale | 将 Mac 的 tailnet 地址作为面板的手动直连地址，与原 PWA 互不冲突 |

默认与原插件一致，MQTT 和 Cloudflare 快速隧道可以按原始行为自动启动。`relayUrl` 在原插件里默认就是空字符串；面板显示“中转隧道未启用”只表示尚未配置 relay，不表示其他公网线路被禁用。

若明确只需要局域网、不希望启动这两类公网服务：

```bash
./ai_hub/stop.sh
./ai_hub/start.sh --offline
```

也可以显式恢复完整线路行为：

```bash
./ai_hub/stop.sh
./ai_hub/start.sh --all-transports
```

这个参数等价于 `CWB_AI_HUB_OFFLINE=0`。**它只恢复线路能力，不会替你填写中转地址、账号或凭据**。各公网服务仍应在面板中逐项配置；除局域网外的真实 App 路径目前均标为待实测，不能仅凭原插件代码存在就视为已验证。

停止：

```bash
./ai_hub/stop.sh
```

这不会停止工作台或它正在运行的 CLI。

## 当前适配范围

- 工作台项目/会话列表、历史消息和工具卡投影；
- Claude、Codex、Antigravity 新建会话（通过 AI-HUB 的 CLI 预设标识）；
- 文本与图片发送、queue/steer、停止、改名、归档、置顶和已读同步；
- 工作台权限审批与 AskUserQuestion 的回答映射；
- 三家模型目录和当前会话模型/思考强度切换；
- 工作台 SSE → AI-HUB mux → 原有加密移动 SSE。

DSH 专属的插件安装、宿主设置、日程、Forge 等写操作在 Workbench 模式下明确拒绝。已有会话不能在 Claude/Codex/Antigravity 之间换家；请新建对应 CLI 的会话。

## 验证状态与边界

**真机已确认（2026-12-11）**：现有 AI-HUB App 扫码配对成功，可以新建对话并收到回复。审批/提问、图片、queue/steer、模型切换、断线恢复和公网中转仍应分别验收，不把这次结果扩大解释为所有页面均已兼容。

桥接代码位于插件的 `lib/mobile/workbench/`，测试位于 `test/workbench-bridge.test.cjs`。自动测试可以证明字段映射、队列、模型、审批和断连处理，但不能替代逐项真机联调：AI-HUB 手机 App 源码不在这个公开仓库里，部分业务字段和客户端降级行为只能从宿主实现与真机验证确认。

当前工作台已有的 Tailscale PWA 保持独立、可继续使用。AI-HUB 兼容宿主是可选组件，不改变工作台的默认 Python 依赖和启动流程。

## 测试

在插件目录运行桥接测试：

```bash
node --test test/workbench-bridge.test.cjs
node test/lan-direct-e2e.cjs
node test/sidecar-facade.cjs
```

宿主已启动且已在面板开启局域网入口时，可运行真实加密协议冒烟测试：

```bash
DSH_HOME="$PWD/../pty-cli-workbench/.run/ai-hub/dsh" node test/workbench-live.cjs
```

该脚本创建一次性测试设备，加密读取会话与历史，结束时吊销设备；不发送消息。脚本不会打印配对票据或设备凭据。

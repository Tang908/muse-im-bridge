# 飞书长连接通道实施规范（推荐）

> 本文件配合根目录 [`AGENTS.md`](../AGENTS.md) 使用，定义飞书开放平台官方 WebSocket 长连接 daemon（`feishu_bridge.py`）的具体实现要求。

---

## 1. 依赖与目录

- 目录：`~/workspace/feishu-bridge/`
- 独立 venv 依赖：`lark-oapi`、`Pillow`
- 凭证文件：`state/credentials.json`（权限 `0600`，目录 `0700`），仅存 `app_id` 与 `app_secret`。

---

## 2. 飞书开放平台准备要点

1. 推荐直接点击飞书开放平台首页的 **「创建飞书 智能体 应用」**，官方会自动预置机器人能力、所需权限与事件配置，创建完直接拿到 `App ID` 和 `App Secret` 即可。
2. 如果采用空白企业自建应用手动配置，则需开启 **机器人** 能力，开通权限（`im:message.p2p_msg:readonly`、`im:message:send_as_bot`、`im:resource`、`im:message:readonly`），并在 `feishu_bridge.py serve` 连上飞书后，于 **事件与回调** 中选择 **使用长连接接收事件（WebSocket）**、添加 `im.message.receive_v1` 并发布版本。

---

## 3. `feishu_bridge.py` 必须实现的 4 项关键机制

### 3.1 云端代理环境 WebSocket TLS 适配
- `lark-oapi` 的 WebSocket 客户端默认将代理设为 `proxy=None`（直连），在需要走 `https_proxy` 的云电脑/容器环境里会被透明代理拦截并报 `SSL: WRONG_VERSION_NUMBER`。
- daemon 启动时必须检查 `https_proxy` / `HTTPS_PROXY` 环境变量；若存在，显式将 WebSocket 客户端连接参数配置为经该代理出站。

### 3.2 长连接「假活」看门狗
- 仅检查进程 PID 无法发现「进程活着但 WebSocket 已死」的假活状态。
- 挂接 SDK 的 `on_reconnecting` / `on_reconnected` 回调记录连接状态与断线时间：
  - 若断开（或启动后未就绪）超过 **90 秒**，daemon 主动退出，由 5 秒保活 Hook 立即拉起新进程。
  - 将重连间隔压至 **10 秒**、随机抖动 **5 秒**、心跳间隔 **30 秒**；由于服务端下发配置会覆盖本地参数，看门狗循环需**每 5 秒检查并重申**上述参数。

### 3.3 陌生人防护与首条消息暂存
- 只处理 `chat_type == "p2p"` 单聊消息，按 `message_id` 去重（保留最近 1000 条）。
- 收到非白名单 `open_id` 发来的消息时：
  - 不回复、不入 `inbox/`；
  - 将发信人 `open_id` 与首条消息暂存到 `state/pending_senders.json`，并在 Muse 主聊天向管理员报告请求确认；
  - 管理员确认后执行 `feishu_bridge.py approve <open_id>`：写入 `state/allowlist.json` 并将暂存的首条消息自动补入 `inbox/`，用户无需重发。

### 3.4 凭证保护与日志打码
- 缺少 `state/credentials.json` 时明确报错「未配置凭据，尚未启动」，绝不伪装连通。
- 日志中对连接票据（`access_key`、`ticket`、`tenant_access_token` 等）统一脱敏打码；若 `App Secret` 曾通过普通聊天窗口传输，建议验收通过后在飞书开放平台重置一次 Secret 并更新本地凭证文件。

---

## 4. 排障速查（飞书专属）

- **启动报 `SSL: WRONG_VERSION_NUMBER`**：检查 `https_proxy` 是否已正确传入 `lark.ws.Client`。
- **发消息没反应但 `/ping` 也没回**：检查飞书开放平台 **事件与回调** 是否已保存「长连接」并订阅 `im.message.receive_v1`，以及改完权限/事件后是否点击了**发布版本**。
- **图片下载失败**：检查是否漏勾 `im:resource` 权限并重新发布。
- **偶尔断线长时间无响应**：查看看门狗日志是否触发 90 秒断线退出，并确认重连 10s / 心跳 30s 参数未被服务端覆盖。

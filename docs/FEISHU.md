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
2. 如果采用空白企业自建应用手动配置，则需开启 **机器人** 能力，开通权限（`im:message.p2p_msg:readonly`、`im:message:send_as_bot`、`im:resource`、`im:message:readonly`，可选 `im:message.reactions:write_only` 用于已读表情反馈），并在 `feishu_bridge.py serve` 连上飞书后，于 **事件与回调** 中选择 **使用长连接接收事件（WebSocket）**、添加 `im.message.receive_v1` 并发布版本。
3. 若使用智能体模板后未默认开通 `im:message.reactions:write_only`，桥接会自动降级并在主聊天提醒，随时去后台补开并重新发布版本即可生效。

---

## 3. `feishu_bridge.py` 必须实现的 7 项关键机制

### 3.1 云端代理环境 WebSocket TLS 适配
- `lark-oapi` 的 WebSocket 客户端默认将代理设为 `proxy=None`（直连），在需要走 `https_proxy` 的云电脑/容器环境里会被透明代理拦截并报 `SSL: WRONG_VERSION_NUMBER`。
- daemon 启动时必须检查 `https_proxy` / `HTTPS_PROXY` 环境变量；若存在，显式将 WebSocket 客户端连接参数配置为经该代理出站。

### 3.2 三层长连接「假活」看门狗
经 HTTP CONNECT 代理出网时，长连接可能被代理不定期掐断（日志表现为 `receive message loop exit, err: no close frame received or sent`），且 `lark-oapi` 的 `_disconnect()` 在死连接上等待 `conn.close()` 会挂死，导致重连逻辑无法执行、内部 `_conn` 仍保持非空。因此必须实现**三层看门狗**（不能仅监控进程 PID 或只看 `_conn is not None`）：

1. **第一层：收紧 SDK 参数**
   - 设置 `_reconnect_interval = 10`（秒）、`_reconnect_nonce = 5`（秒）、`_ping_interval = 30`（秒）；
   - 因服务端下发配置可能覆盖本地参数，看门狗循环需定期检查并重申上述值。
2. **第二层：daemon 内看门狗（基于 socket 真实状态判活 + `_disconnect()` 超时保护）**
   - **真实判活条件**：`_conn` 非空 **且** `close_code` 为空 **且**底层 socket 状态不是 `CLOSING` / `CLOSED`。
   - **防止 `_disconnect()` 挂死**：为 SDK 的 `_disconnect()` 外包 **8 秒超时**，超时则强制重置连接状态，避免阻塞重连循环。
   - **主动退出交给 Hook 重启**：
     - 连接断开持续超过 **45 秒**：daemon 主动调用 `os._exit(1)` 退出；
     - 进程启动后 **180 秒**内始终未连上：同样主动退出。
   - **心跳写入（防旧心跳误杀）**：看门狗每 **10 秒**原子写入 `state/heartbeat.json`（如 `{"at": "<ISO时间>", "conn_up": true/false}`）。**进程一启动必须立刻写入一次初始心跳**（连上前 `conn_up: false`），避免 Hook 在新进程建连前读到上一代进程残留的旧心跳而反复杀掉新进程。
3. **第三层：Hook 外部保活（5 秒轮询，兜底进程冻结/死锁）**
   - daemon PID 不存在：直接拉起新进程；
   - PID 存在但 `state/heartbeat.json` 超过 **180 秒**未更新：判定进程冻结或真假活，先 `kill`、等 2 秒后 `kill -9`，再拉起新进程。

> **预期自愈时间与已知局限**：
> - socket 断开（进程未冻结）：45 秒判定 + 5 秒 Hook 轮询 + 约 2 秒建连，**约 1 分钟内**自愈。
> - 进程冻结/死锁：180 秒心跳过期 + 强杀重启，**约 3 分半钟**自愈（可用 `kill -STOP <pid>` 冻结进程做真假活实测）。
> - **已知局限**：断线窗口期内用户发出的消息，飞书长连接不保证补投，看门狗用于大幅缩短断线窗口，但无法找回断线期间已丢失的消息；VM 休眠/重启期间 Hook 同样暂停，恢复后会自动拉起 daemon。

### 3.3 陌生人防护与首条消息暂存
- 只处理 `chat_type == "p2p"` 单聊消息，按 `message_id` 去重（保留最近 1000 条）。
- 收到非白名单 `open_id` 发来的消息时：
  - 不回复、不入 `inbox/`；
  - 将发信人 `open_id` 与首条消息暂存到 `state/pending_senders.json`，并在 Muse 主聊天向管理员报告请求确认；
  - 管理员确认后执行 `feishu_bridge.py approve <open_id>`：写入 `state/allowlist.json` 并将暂存的首条消息自动补入 `inbox/`，用户无需重发。

### 3.4 凭证保护与日志打码
- 缺少 `state/credentials.json` 时明确报错「未配置凭据，尚未启动」，绝不伪装连通。
- 日志中对连接票据（`access_key`、`ticket`、`tenant_access_token` 等）统一脱敏打码；若 `App Secret` 曾通过普通聊天窗口传输，建议验收通过后在飞书开放平台重置一次 Secret 并更新本地凭证文件。

### 3.5 Reaction 已读反馈与自动降级
- 白名单有效单聊消息（非 `/ping`、`/status`）写入 `inbox/` 后，daemon 异步调用飞书 Reaction 接口（`POST /open-apis/im/v1/messages/:message_id/reactions`）给该消息贴上 `THINKING` 表情（飞书合法枚举），给用户秒级「已收到、正在思考」反馈。
- 普通回复从 `outbox/` 成功送达后，自动撤回该 `THINKING` 表情（撤回失败直接忽略）。
- **降级保护**：Reaction 属于体验增强，任何调用失败只记一条 `WARN` 日志，绝不阻塞或中断主收发链路；若检测到权限不足，自动在内存中关闭 Reaction、写入状态文件并通过 Hook 在主聊天一次性提示管理员补开 `im:message.reactions:write_only` 权限，避免反复报错刷屏。

### 3.6 出站消息 `uuid` 幂等防重发
- 每个 `outbox` 任务入队时生成唯一 UUID4 `task_id`。
- daemon 调用飞书发消息接口（`CreateMessageRequestBody`）时，将 `uuid` 字段传入（长度 ≤ 50 字符），网络抖动重试时由飞书服务端自动去重，杜绝重复消息。
- 若一条回复拆分为多条出站子消息（如文字 + 图片/音频文件），由 `task_id + 序号 + 类型` 哈希派生确定且唯一的 36 位子消息 `uuid`，既避免冲突又保证重试幂等。

### 3.7 等待超过 120 秒的处理回执

1. 白名单普通消息成功入队时，`Sender.note_queued` 记录会话、消息 ID 和入队时间。合并认领时关联批次，以最早入队时间计时。排除待审批消息及 daemon 直答命令。
2. daemon 在 outbox 循环中定期调用 `Sender.ack_stale_pending`，即使没有出站文件也要检查。满 120 秒仍未送达正式回复时，向原会话发送「收到，正在处理，稍等一下。」无需等待 Worker 或 Reaction 权限。
3. 每批最多一次。Worker 提前回执和 daemon 兜底共用持久化标记，发送前原子核对该批仍在等待、且尚未发送或排队回执。重试复用同一回执 UUID，重启后恢复待回复记录。回执不计主动推送，不撤回表情，也不重置停滞计时。
4. 正式回复送达后，与撤回 `THINKING` 同步清理该批待回复记录，取消未发出的回执。撤回失败不影响清理。仅写入 outbox 时保留待送达记录。

---

## 4. 排障速查（飞书专属）

- **启动报 `SSL: WRONG_VERSION_NUMBER`**：检查 `https_proxy` 是否已正确传入 `lark.ws.Client`。
- **发消息没反应但 `/ping` 也没回**：检查飞书开放平台 **事件与回调** 是否已保存「长连接」并订阅 `im.message.receive_v1`，以及改完权限/事件后是否点击了**发布版本**。
- **图片下载失败**：检查是否漏勾 `im:resource` 权限并重新发布。
- **偶尔断线长时间无响应 / 日志报 `no close frame received or sent`**：检查看门狗日志是否触发 45 秒 socket 断线退出或 `_disconnect()` 8 秒超时重置，核对 `state/heartbeat.json` 更新时间，并确认重连 10s / 心跳 30s 参数未被服务端覆盖。
- **新进程刚拉起就被 Hook 杀掉（重启死循环）**：确认 daemon 是否在进程启动后、WebSocket 建连前即刻写入初始 `state/heartbeat.json`（`conn_up: false`），避免 Hook 误读上一代进程的过期心跳。
- **未出现 `THINKING` 思考表情**：检查主聊天或日志是否提示缺少 `im:message.reactions:write_only` 权限；补开权限并重新发布应用版本后重启 daemon 即可恢复（缺失权限期间会自动降级，不影响正常收发）。
- **有表情或回执却没有结果**：先查是否已认领，再查正式回复是否入队。认领满 600 秒无回复，检查 Hook 是否发出 `feishu_worker_stuck` 及主聊天交接记录。已入队则查出站重试与 `failed/`。详见[公共规范](../AGENTS.md)第 4 节。
- **快速定位未知故障**：运行 `python3 doctor.py` 检查权限、代理、连通性、daemon、看门狗心跳、Worker 处理进度、Hook 与队列积压。

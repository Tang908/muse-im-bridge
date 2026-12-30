# Muse IM Bridge

> 将个人 AI 助理 [Meta Muse](https://muse.ai) 接入常用国内即时通讯软件（**主推飞书官方长连接，备选微信 ClawBot/iLink**）——回复由 Muse 本人（带完整记忆、工具与上下文）生成，**无需自备服务器、无需公网入站端口**。

---

## 通道选择：飞书 vs 微信（利弊对比）

本项目采用**通道与核心解耦**的本地文件队列架构，同一套 Hook、常驻热 Worker、偏好档案与安全护栏可无缝切换底层 IM 通道。部署前请根据自身需求选择：

| 对比维度 | 飞书机器人长连接（主推） | 微信 ClawBot / iLink（备选） |
| --- | --- | --- |
| **接入方式** | 飞书开放平台官方 WebSocket 长连接 | 腾讯公开的 ClawBot / iLink 长轮询协议 |
| **使用门槛** | 手机需安装飞书 App（免费，国内直连） | **免装新 App**，直接在个人微信单聊使用 |
| **出站稳定性与限流** | **高**，官方配额透明，无静默吞消息 | **存在黑盒冷却/限流风险**，实测可能出现接口返回成功但手机收不到的静默丢弃 |
| **登录态有效期** | `App ID + App Secret` **长期有效，免续期** | 约 **30 天过期**，需提前（第 25 天）重新扫码续期 |
| **语音与媒体支持** | 文字、图片、文件、音频文件卡片均稳定 | 可收语音/图/文件；机器人发语音条会被静默丢弃，需降级为音频文件卡片 |
| **收到消息即时反馈** | **支持秒贴 `THINKING` 表情（Reaction）已读反馈，回复后自动撤回**（无权限自动降级） | 仅靠「正在输入」状态（高频调用易触发限流） |
| **推荐人群** | 追求长期稳定、高频聊天或定时推送的用户 | 强依赖微信入口、不想装额外 App、能接受偶发重连或每月续期的轻度用户 |

> **建议**：日常主力优先选 **飞书长连接**；仅在接收端不便安装飞书时再选 **微信 ClawBot**。由于核心架构解耦，后续随时可半天内无痛切换。

---

## 核心架构（通道可插拔）

```text
用户 IM（飞书 / 微信） ──▶ 通道 daemon（跑在 Muse VM 上，只负责收发搬运）
                                  │ 写入 inbox/*.json
                                  ▼
                     5 秒保活 Hook ──▶ 守护 daemon + 唤醒/兜底常驻热 Worker
                                  │                        │ 生成回复
                                  │                        ▼
                                  │                 写入 outbox/*.json
                                  ▼
                     通道 daemon 发送回 IM ◀──┘（主动消息预算）
```

---

## 长任务反馈与 Worker 轮换

飞书消息入队满 2 分钟仍未送达正式回复时，桥接服务会补发一次处理回执。启用常驻热 Worker 后，Hook 每 5 秒检查处理进度。认领满 10 分钟仍未产出正式回复时，Hook 唤醒 Muse 主聊天核查停滞。每处理 30 轮，主聊天在空闲时安排交接，保留个人偏好和近期对话。

**已有部署需要更新本地脚本和 Hook**。可把下面这段话发给 Muse 主聊天：

```text
请重新读取 https://github.com/Tang908/muse-im-bridge 的 AGENTS.md 和当前通道规范，保留现有凭据、白名单、偏好及未完成任务。更新认领与回复进度记录、前台等待、保活 Hook、主聊天交接规则和体检脚本。飞书通道还要启用 120 秒一次性处理回执。请按验收清单在隔离环境测试超时、去重和轮换，再验证实际收发，说明哪些项目尚未验证。
```

## 快速开始

### 路径 A：部署飞书长连接（推荐）

#### 第一步：在飞书开放平台一键创建智能体应用（约 1 分钟）

1. 打开 [飞书开放平台](https://open.feishu.cn/app)，直接点击首页横幅 **「创建飞书 智能体 应用」**（官方已一键预置智能体所需的全部权限与长连接事件配置，个人也可免费建团队）。
2. 创建成功后，直接复制页面给出的 `App ID` 和 `App Secret`。
3. 如需给家人或团队成员使用，在应用后台 **版本管理与发布** 中把 **可用范围** 加上对应成员即可。

#### 第二步：发给你的 Muse 开始部署

新开一个 Muse 对话，发送下面指令：

```text
请通读仓库中的 AGENTS.md（https://github.com/Tang908/muse-im-bridge/blob/main/AGENTS.md）和飞书通道规范 docs/FEISHU.md（https://github.com/Tang908/muse-im-bridge/blob/main/docs/FEISHU.md），按规范实施飞书长连接桥接。

我已了解能力边界与非官方桥接风险，确认如下偏好：
1. 时区设置为 Asia/Shanghai，允许主动发送消息的时段为 09:00–22:00。
2. 开启「常驻热 Worker」（8–14 秒级回复，不介意界面显示忙碌状态）。
3. 开启「用量提醒」（70% / 85% / 95% 阈值提醒）。
4. 保持通用个人助手风格（简洁清晰、适合手机阅读；后续通过 preferences.md 自定义）。

请先完成桥接程序、独立 venv、保活 Hook 与 dry-run 自检，准备好后告诉我，我再提供飞书 App ID 和 App Secret。
```

---

### 路径 B：部署微信 ClawBot（备选）

如果确实需要直接留在微信里使用，先阅读 [`docs/WECHAT.md`](docs/WECHAT.md) 中的限制说明，然后向 Muse 发送：

```text
请通读仓库中的 AGENTS.md（https://github.com/Tang908/muse-im-bridge/blob/main/AGENTS.md）和微信通道规范 docs/WECHAT.md（https://github.com/Tang908/muse-im-bridge/blob/main/docs/WECHAT.md），按规范实施微信 ClawBot 桥接。

我已了解非官方微信通道的静默限流风险与 30 天续期限制，确认如下偏好：
1. 时区设置为 Asia/Shanghai，允许主动发送消息的时段为 09:00–22:00。
2. 开启「常驻热 Worker」。
3. 开启「用量提醒」（70% / 85% / 95%）与第 25 天微信内自动提醒续期流程。
4. 出站语音自动降级为轻量音频文件卡片。

请先完成桥接程序、Hook 与自检，准备好扫码时再发二维码图片给我。
```

---

## 仓库目录

- [`AGENTS.md`](AGENTS.md) — 公共核心规范（队列架构、5 秒保活 Hook、连发 2 秒防抖合并、常驻热 Worker、`doctor.py` 一键体检、安全分级、主动消息预算与验收清单）。
- [`docs/FEISHU.md`](docs/FEISHU.md) — 飞书官方长连接完整实施规范（含代理 TLS 修复、三层假活看门狗、Reaction 已读反馈、出站 `uuid` 幂等防重发、首条消息暂存白名单）。
- [`docs/WECHAT.md`](docs/WECHAT.md) — 微信 ClawBot / iLink 备选通道实施规范（含协议要点、语音降级音频文件、第 25 天自动续期）。
- [`docs/LESSONS_LEARNED.md`](docs/LESSONS_LEARNED.md) — 微信与飞书接入、长连接恢复和 Worker 停滞排查经验。
- [`preferences.example.md`](preferences.example.md) — 通用个人助手偏好档案模板。

---

## 致谢（Acknowledgements）

本项目的核心架构思路（「本地文件队列 + 5 秒保活 Hook + 常驻热 Worker + 主动消息预算 + 用量提醒」）最初源自 [@LuckyQXQ](https://github.com/LuckyQXQ) 分享的微信 ClawBot 直连 Muse 工作流指南。在此基础上，本项目进行了多通道解耦、飞书官方长连接改造，并补充了云端代理 TLS 修复、长连接假活看门狗与首条消息暂存白名单等工程实践。感谢 [@LuckyQXQ](https://github.com/LuckyQXQ) 的开创性工作与开源社区的分享精神。

## 免责声明与协议

本项目为社区维护的非官方 Muse 桥接规范与经验文档（飞书侧采用官方开放平台接口，Muse 侧依赖 VM Hook 与 Worker 机制）。平台政策或接口变动可能影响可用性，使用前请自行审计代码并妥善保管个人凭据。

Licensed under the [MIT License](LICENSE).

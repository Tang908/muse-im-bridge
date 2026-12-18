# 微信 ClawBot / iLink 通道实施规范（备选）

> 本文件配合根目录 [`AGENTS.md`](../AGENTS.md) 使用，适用于强依赖个人微信入口、不方便安装飞书 App 的场景。
>
> **风险提示（实施前务必告知用户）**：微信 ClawBot / iLink 为非官方个人桥接通道，实测存在**黑盒出站限流/冷却期（接口返回 200 但手机静默收不到消息）**、**机器人语音条被静默丢弃**以及**约 30 天登录态过期需重扫码**等限制。如追求长期稳定，请优先选择 [`docs/FEISHU.md`](FEISHU.md)。

---

## 1. 依赖与协议参考

- 目录：`~/workspace/wechat-bridge/`
- 独立 venv 依赖：`pycryptodome`、`qrcode[pil]`、`Pillow`
- 协议以腾讯官方公开仓库 `Tencent/openclaw-weixin` 的 `docs/protocol.md` 及 `src/` 最新源码为准，实施前请重新核对，不要将下文参数当作永久不变的事实。

---

## 2. 协议与实现要点

- **默认接口**：API `https://ilinkai.weixin.qq.com`；CDN `https://novac2c.cdn.weixin.qq.com/c2c`。
- **命令接口**：
  - `bridge.py login`：请求 `POST /ilink/bot/get_bot_qrcode?bot_type=3`，渲染放大 3 倍的 PNG 二维码发给用户扫码；轮询 `GET /ilink/bot/get_qrcode_status`（处理 `wait / scaned / confirmed / expired / need_verifycode / scaned_but_redirect`）；确认后保存 `bot_token`、`ilink_bot_id`、`baseurl`、`ilink_user_id` 到 `state/credentials.json`（`0600`）。
  - `bridge.py serve`：单实例锁；长轮询 `POST /ilink/bot/getupdates`（带游标 `get_updates_buf`）收消息；错误码 `-14` 表示会话过期，写过期标记并等待重登恢复。
  - `bridge.py status`：输出非敏感健康状态。
- **鉴权请求头**：`AuthorizationType: ilink_bot_token`、`Authorization: Bearer <bot_token>`、`X-WECHAT-UIN`（随机 uint32 十进制字符串 base64）、`iLink-App-Id: bot`、`iLink-App-ClientVersion`，请求体带 `base_info`（`channel_version` 以 `openclaw-weixin` 版本号开头）。
- **发消息**：`POST /ilink/bot/sendmessage`（`message_type=2`、`message_state=2`），带最近一次用户消息的 `context_token`（单独存 `0600`，不写进 inbox）；`item_list` 一次一个元素，文字与媒体分开发；长文本按约 1800 字分片并加 `(i/n)` 前缀。
- **媒体加解密**：
  - 上传先调 `getuploadurl`，文件用 AES-128-ECB + PKCS#7 加密后上传，读取响应头 `x-encrypted-param`；超时单独设 **120 秒**，网络错误/5xx 最多重试 3 次。
  - 下载优先用 `full_url`，图片密钥兼容 `image_item.aeskey`（hex）以及 `media.aes_key`（16 字节原始值 base64 或 32 位 hex 的 base64）。
- **语音处理（关键坑）**：
  - 接收用户语音时优先取微信自带转写字段 `text`，无转写再转录音频。
  - **禁止直接发 `voice_item` 语音条**（服务端会静默丢弃）；出站语音自动降级为轻量音频文件卡片（如单声道约 32kbps mp3），附简短文字提示点击播放。
- **严格白名单**：只接受 `message_type=1`、无 `group_id`、且 `from_user_id` 严格等于扫码绑定账号的消息；绝不做「首个发消息的人自动配对」。
- **谨慎使用「正在输入」**：`sendtyping` 每轮会多消耗额外接口调用，容易加速触发限流，默认建议关闭。

---

## 3. 登录态约 30 天过期：提前续期流程

1. 绑定当天记录日期，配置定时任务在**第 25 天**触发。
2. 从第 25 天起每天上午向微信发一条主动提醒（受主动消息预算约束），请用户回复「续期」。
3. 收到「续期」后再实时生成二维码 PNG，通过 outbox 直接发到微信聊天窗（用户长按识别确认即可，无需打开 Muse）；二维码仅几分钟有效，切勿提前生成干等。
4. 检测到 `state/credentials.json` 更新后自动停止每日提醒；若已超过 30 天通道断开，只能回 Muse 主聊天发二维码重新扫码。

---

## 4. 排障速查（微信专属）

- **接口返回 200 但手机收不到回复（静默吞消息）**：
  - 先让用户彻底重启微信排除客户端缓存；
  - 暂停发送消息冷却 15–30 分钟后发 `/ping` 测试；
  - 仍无恢复则重新扫码换新会话，或按 [`docs/FEISHU.md`](FEISHU.md) 切换至飞书长连接通道。
- **云端扫码登录失败**：备选方案是在本地完成一次官方登录，再通过安全方式将凭证文件传到 VM（不要把凭证粘贴到普通聊天记录里）。

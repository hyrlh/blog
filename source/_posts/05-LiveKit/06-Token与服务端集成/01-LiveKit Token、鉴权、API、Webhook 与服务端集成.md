---
title: LiveKit Token、鉴权、API、Webhook 与服务端集成
date: 2026-12-28 02:40:00
tags:
  - LiveKit
  - Token
  - JWT
  - Webhook
  - API
  - 服务端集成
categories:
  - LiveKit
comments: true
---
本文梳理 LiveKit 的 token 签发、JWT grant、服务端 API、Webhook 和后端集成边界。重点是把身份认证、能力授权、房间状态和异步事件分开设计。

## 1. Token 的职责

Token 通常携带：

- participant identity。
- room name 或 room join grant。
- publish/subscribe 权限。
- publish source、codec 或特定 track 权限。
- metadata、attributes 和自定义 claims。
- 过期时间、签发者和密钥标识。

Token 是客户端 JOIN 的凭证，不应把长期 API secret 放入浏览器。后端应根据用户登录态、业务房间和租户策略签发短期 token。

## 2. 认证和授权分层

```text
业务用户登录
  → 后端校验用户与房间关系
  → 生成 LiveKit JWT grant
  → 客户端使用 token JOIN
  → Server 校验签名和 grant
  → 每次 publish/subscribe/API 再校验权限
```

登录成功不能自动推出有媒体权限。房间加入、发布、订阅和管理权限是独立层次。

## 3. 服务端 API

Server API 适合后端执行：

- 创建/删除 room。
- 查询 room/participant/track。
- 更新 participant metadata/permissions。
- 删除 participant。
- 管理 ingress/egress。
- 触发录制或导出任务。

API secret 只能在受控后端使用。API 调用应设置超时、重试、幂等 key 和审计日志。

## 4. Webhook

Webhook 是异步事件通知通道，常见事件包括 room started/finished、participant joined/left、track published/unpublished、egress/ingress 状态。

处理 webhook 必须：

1. 验证签名。
2. 检查 timestamp/重放窗口。
3. 使用 event ID 做幂等。
4. 快速返回，耗时任务放入队列。
5. 记录原始事件和处理结果。

Webhook 到达顺序可能受网络和重试影响，业务状态机不能只按到达顺序覆盖最终状态。

## 5. 多租户和身份映射

LiveKit identity 应与业务用户 ID 有明确映射。建议记录：

```text
tenant_id
business_user_id
livekit_identity
room_name
participant_sid
session_id
```

不要用可变昵称作为唯一 identity。重连和多设备登录时，需要定义是否允许同名 identity、是否踢出旧会话和如何恢复权限。

## 6. Token 轮换和过期

短期 token 降低泄露风险，但客户端需要在过期前刷新。刷新流程要区分：

- token refresh 不重建媒体连接。
- signal reconnect 需要新的 token。
- full reconnect 需要 token、room、participant 状态一致。
- 用户权限撤销后是否立即断开已有连接。

## 7. 安全边界

需要保护：

- API key/secret。
- Webhook signing key。
- Redis 密钥和部署配置。
- room 名称和 participant identity 的枚举风险。
- 录制文件和对象存储 URL。

日志中不要输出完整 JWT、API secret 或 webhook 原文中的敏感 claim。

## 8. 集成排错

### JOIN 被拒绝

检查 token 签名、过期时间、room grant、identity 冲突、Server 时间和 URL。

### 能加入但不能发布

检查 publish grant、source 权限、codec 限制和后端签发逻辑。

### Webhook 重复或乱序

检查签名、event ID、重试策略、幂等表和队列消费状态。

## 9. 验证范围

本文结合 LiveKit Server `fb1bd90963fd79cb0f6fd61926497a802c159682` 的服务端结构和客户端 SDK `e2af19f5f17ea1005ddb998fe967da63027335e3` 的 join/reconnect 逻辑整理。未在本地部署完整 API/Webhook 生产链路，具体 endpoint 和 payload 应以部署版本协议为准。

## 10. 总结

1. Token 负责会话凭证和能力授权，业务登录系统负责用户身份。
2. API secret 只应存在于后端，客户端只获得短期 JWT。
3. Webhook 必须验签、去重、异步处理并容忍重试和乱序。
4. 多租户系统要稳定映射业务用户、LiveKit identity、room 和 participant SID。
5. 权限撤销、token refresh 和 full reconnect 需要统一状态机。

---
title: LiveKit 知识体系总览
date: 2026-12-27 23:30:00
tags:
  - LiveKit
  - 实时通信
  - 知识体系
categories:
  - LiveKit
comments: true
---
本文是 **LiveKit** 知识域的总览母篇，先建立地图、边界、版本维度和后续输出顺序。详细机制会继续拆成专题篇、实践篇和排错篇。

LiveKit 知识域区分 Server、客户端 SDK、前端房间体验、后端集成、部署和监控，覆盖从媒体发布订阅到生产故障排查的完整路径。

**知识域类型**：产品和平台
**文章定位**：知识域总览母篇
**后续首篇**：LiveKit 整体架构和部署拓扑

## 推荐一级章节

1. 整体架构和部署拓扑
2. Server、Room、Participant、Track 和事件模型
3. Web、iOS、Android、Flutter 等客户端 SDK
4. 信令、媒体发布订阅、DataChannel 和权限
5. SFU、转发、录制、Ingress、Egress 和代理
6. Token、鉴权、API、Webhook 和服务端集成
7. 前端状态管理、房间 UI、设备切换和用户体验
8. 后端部署、Redis、云原生、监控和扩展
9. 性能、网络、日志、版本兼容和故障排查

## 版本与兼容性维度

本知识域重点记录：LiveKit Server、客户端 SDK、协议、依赖服务和部署环境。

每篇专题文章都需要说明当前基线、适用环境、实现差异、验证命令和工作草案或实验特性的状态。单一平台的实测结果会标注平台，避免直接扩大为通用结论。

## 统一文章节奏

后续文章沿用通用知识规范：

1. 文章定位、前置知识和覆盖边界
2. 概念总览和整体架构
3. 最小示例、核心 API、协议或数据流
4. 内部机制和状态变化
5. 边界、错误模式、安全、兼容性和性能
6. 版本、平台、工具和实现差异
7. 综合实验、案例、工程选型和排错
8. 总结、参考依据和关联篇目

## 当前状态

该知识域已建立目录和输出路线，后续按需求继续产出详细母篇和专题篇。

## 已发布专题

- [LiveKit Server、Room、Participant、Track 与事件模型](./01-Server-Room-Participant-Track/01-LiveKit%20Server、Room、Participant、Track%20与事件模型/)
- [LiveKit JS SDK Room、RTCEngine 与发布订阅状态机](./02-JS-SDK-房间状态与媒体订阅/01-LiveKit%20JS%20SDK%20Room、RTCEngine%20与发布订阅状态机/)
- [整体架构、部署拓扑与数据流](./00-整体架构与部署拓扑/01-LiveKit%20整体架构、部署拓扑与数据流/)
- [信令、媒体发布订阅、DataChannel 与权限](./04-信令媒体与权限/01-LiveKit%20信令、媒体发布订阅、DataChannel%20与权限模型/)
- [Token、鉴权、API、Webhook 与服务端集成](./06-Token与服务端集成/01-LiveKit%20Token、鉴权、API、Webhook%20与服务端集成/)
- [后端部署、Redis、云原生与监控扩展](./08-部署Redis与监控/01-LiveKit%20后端部署、Redis、云原生与监控扩展/)
- [性能、网络、日志、版本兼容与故障排查](./09-性能网络与排错/01-LiveKit%20性能、网络、日志、版本兼容与故障排查/)
- [SFU、转发、录制、Ingress、Egress 与代理](./05-SFU转发录制与代理/01-LiveKit%20SFU、转发、录制、Ingress、Egress%20与%20代理/)

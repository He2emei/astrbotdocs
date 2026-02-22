# OneBot V11 WebSocket Support Investigation

**状态**: `进行中`
**创建日期**: 2026-02-17

## 背景 (Context)
用户询问为何 AstrBot (NapCat/OneBot V11) 似乎只支持反向 WebSocket (Reverse WS)，而不支持正向 WebSocket (Forward WS)，并希望了解 GitHub Issues 上的相关讨论。

## 计划 (Plan)
- [ ] 搜索网络/GitHub Issues 关键词: `AstrBot OneBot 正向 WebSocket`, `AstrBot NapCat reverse ws only`, `AstrBot connect to onebot`.
- [ ] 检查代码库 `astrbot/core/platform/` 下的 OneBot 实现，确认是否真的只实现了 Server 端 (Reverse WS) 而没有 Client 端 (Forward WS)。
- [ ] 总结原因（例如：架构设计选择、反向 WS 更适合内网穿透等）。

## 当前进展 (Progress)
- 已创建计划文档。
- 即将开始搜索和代码审计。

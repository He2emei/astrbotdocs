# Analyze Message Lifecycle

**状态**: `已完成`
**创建日期**: 2026-02-18

## 背景 (Context)
用户希望了解一条 QQ 消息从接收到处理完成的完整生命周期，包括 LLM 调用次数和提示词构建方式。需要深入源码分析并撰写文档。

## 计划 (Plan)
- [x] 分析 `astrbot/core` 目录结构
- [x] 追踪 `aiocqhttp` 消息接收 (`AiocqhttpAdapter`)
- [x] 分析 Pipeline 处理流程 (`PipelineScheduler`, `ProcessStage`)
- [x] 分析 LLM 交互逻辑 (`InternalAgentSubStage`, `MainAgent`, `AgentRunner`)
- [x] 分析 Prompt 构建与 Provider 调用 (`OpenAIProvider`)
- [x] 撰写 `he2emei/docs/architecture/message-lifecycle.md`
- [x] 更新 `he2emei/docs/README.md` 索引
- [x] 归档任务

## 当前进展 (Progress)
文档已撰写完毕，涵盖了从消息接入、Pipeline 处理、Agent 构建、Prompt 注入到 LLM ReAct 循环的全过程。

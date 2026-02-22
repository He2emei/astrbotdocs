# 消息生命周期详解 (Message Lifecycle Deep Dive)

*最后更新: 2026-02-18*

本文详细解析一条 QQ 消息从用户发送到 AstrBot 处理完成并回复的全过程，涵盖代码路径、提示词构建及 LLM 交互细节。

## 1. 消息接入 (Input Phase)

**文件**: `astrbot/core/platform/sources/aiocqhttp/aiocqhttp_platform_adapter.py`

当用户在 QQ 发送消息时，OneBot 客户端（如 NapCat）通过反向 WebSocket 将事件推送到 AstrBot。

1.  **接收**: `AiocqhttpAdapter` 监听 WebSocket 事件（`message`, `notice`, `request`）。
2.  **转换**: `convert_message()` 方法将原始 JSON 事件转换为 AstrBot 统一的 `AstrBotMessage` 对象。
3.  **提交**: `handle_msg()` 将消息封装为 `AiocqhttpMessageEvent`，并调用 `self.commit_event()` 提交到系统事件队列。

## 2. 管道处理 (Pipeline Processing)

**文件**: `astrbot/core/pipeline/scheduler.py`

AstrBot 的核心是一个基于洋葱模型的 Pipeline。`PipelineScheduler` 依次执行各个阶段（Stage）：

1.  **ContentSafetyCheck**: 内容安全检查（敏感词过滤）。
2.  **Preprocess**: 预处理（文本清洗、指令解析）。
3.  **WakingCheck**: 唤醒检查（判断是否包含唤醒词或被 @）。
4.  **RateLimitCheck**: 频率限制检查。
5.  **ProcessStage**: **核心逻辑处理**（见下文）。
6.  **ResultDecorate**: 结果装饰（格式化输出）。
7.  **Respond**: 发送回复。

## 3. 核心逻辑与 Agent 构建 (Process Stage)

**文件**: `astrbot/core/pipeline/process_stage/stage.py` -> `InternalAgentSubStage`

当消息进入 `ProcessStage`，如果判定需要 LLM 处理（例如被唤醒），流程如下：

1.  **分发**: `ProcessStage` 调用 `AgentRequestSubStage`。
2.  **构建**: `InternalAgentSubStage` 调用 `build_main_agent()` (`astrbot/core/astr_main_agent.py`) 构建 `AgentRunner`。

### 3.1 提示词构建 (Prompt Construction)

**文件**: `astrbot/core/astr_main_agent.py`

AstrBot 在此处动态构建发送给 LLM 的上下文（Context），包含以下内容：

*   **System Prompt**:
    *   **Persona**: 人格设定（来自配置或数据库）。
    *   **Skills**: 已加载插件的工具描述（Function Calling 定义）。
    *   **System Reminders**: 当前时间、用户昵称、群组名称等环境信息。
    *   **Router Prompt**: 如果启用了子 Agent（Subagent Orchestrator），会注入路由提示词。
*   **User Message**:
    *   **Text**: 用户发送的文本。
    *   **Images**: 图片链接（如 LLM 支持视觉）。
    *   **Files**: 文件内容摘要（如启用了文件读取）。
    *   **Quoted Message**: 引用消息的内容（会被解析并附加到 Prompt 中）。
*   **Safety Context**: 根据配置（`sanitize_context_by_modalities`），移除 LLM 不支持的消息类型（如向不支持视觉的模型发送图片时，图片会被占位符替换）。

## 4. LLM 交互与 ReAct 循环 (LLM Interaction)

**文件**: `astrbot/core/astr_agent_run_util.py`

`AgentRunner` 执行一个 **ReAct (Reasoning and Acting)** 循环，**最多重复 `max_step` 次**（默认 30 次）。

### 交互流程

1.  **Round 1 (Initial)**:
    *   Agent 将完整的 Prompt（System + User）发送给 LLM Provider。
    *   **LLM 响应**:
        *   Case A: 纯文本回复 -> 循环结束，输出结果。
        *   Case B: **工具调用 (Tool Call)** -> 进入下一轮。

2.  **Round 2+ (Tool Execution)**（如果触发工具）:
    *   AstrBot 解析 Tool Call，执行对应的 Python 函数（如 `weather_plugin.get_weather`）。
    *   将 **工具执行结果 (Tool Result)** 封装为一条 `ToolMessage` 追加到对话历史中。
    *   **再次调用 LLM**: 将更新后的历史记录（包含工具结果）发送给 LLM。
    *   **LLM 响应**: 根据工具结果生成最终回复（或继续调用其他工具）。

3.  **Final Response**:
    *   当 LLM 不再请求调用工具，或达到最大步数时，生成最终文本回复。

### LLM 调用次数统计

*   **最少 1 次**: 纯聊天，无工具调用。
*   **通常 2+ 次**: 涉及工具调用。公式为 `1 (初始) + N (工具调用轮数)`.
*   **流式处理**: 支持流式 (Streaming)，用户可以在 LLM 生成的同时看到打字机效果（通过 `yield` 机制实现）。

## 5. 消息回复 (Output Phase)

**文件**: `astrbot/core/pipeline/respond/respond_stage.py`

1.  `AgentRunner` 生成的 `MessageChain`（消息链）被传递给 `RespondStage`。
2.  `RespondStage` 调用 `platform.send()`。
3.  `AiocqhttpAdapter` 将消息转换为 OneBot 格式 JSON，通过 WebSocket 发回 QQ。

---

### 总结图示

```mermaid
sequenceDiagram
    participant User as QQ User
    participant Adapter as AiocqhttpAdapter
    participant Pipeline as PipelineScheduler
    participant Agent as AgentRunner
    participant LLM as OpenAI/DeepSeek API
    participant Tool as Plugin/Tool

    User->>Adapter: 发送消息 "北京天气怎么样"
    Adapter->>Pipeline: 转换为 AstrBotEvent
    Pipeline->>Agent: 进入 ProcessStage
    Agent->>Agent: 构建 Prompt (Persona + Tools + Context)
    
    loop ReAct Loop (Max 30)
        Agent->>LLM: 发送 Prompt (Chat Completion)
        LLM-->>Agent: 响应: ToolCall("get_weather", loc="Beijing")
        
        alt 是工具调用
            Agent->>Tool: 执行 get_weather("Beijing")
            Tool-->>Agent: 返回 "北京今日晴，25度"
            Agent->>Agent: 将结果追加到对话历史
        else 是最终回复
            LLM-->>Agent: 响应: "北京今天天气不错，晴天25度。"
            break
        end
    end

    Agent->>Pipeline: 返回最终回复
    Pipeline->>Adapter: 发送回复消息
    Adapter->>User: 显示回复
```

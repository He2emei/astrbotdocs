# AstrBot 主动型提醒机制与 LLM 幻觉深度解析

*最后更新: 2026-02-23*

## 背景说明 (Context)

在测试 AstrBot 主动型提醒能力（如：“2分钟后提醒我喝水”）时，我们发现系统虽然能成功将任务存入 SQLite 数据库并在到期后唤醒后台 Agent，但最终目标用户未收到任何消息，且终端抛出了以下崩溃异常：
`error: messages[0].text is required for plain component.`

本文档记录了该问题的排查过程、导致问题的核心 LLM 幻觉机制，以及彻底解决该问题的防御性设计决策。

## 架构与调度链路解析 (Architecture & Flow)

AstrBot 的主动延时提醒功能依赖于一套复杂的时序流转：

1. **设定阶段 (Schedule)**：
   - 用户发送指令。
   - LLM 识别意图，调用工具 `create_future_task`。
   - 框架将该任务（包含 `run_at` 触发时间和附带的 `note` 回调信息）持久化至 `data/data_v4.db` 的 `cron_jobs` 表，并依赖 `APScheduler` 在内存中启动倒计时。
   
2. **唤醒执行阶段 (Woke & Execute)**：
   - 倒计时结束，`manager.py` 拦截到事件。
   - 引擎拉起一个临时的、没有在前端与人类保持实时对话窗口的**主动出击型特工 (Proactive Agent)**。
   - 引擎向该 Agent 下发极度严苛的设定集 `PROACTIVE_AGENT_CRON_WOKE_SYSTEM_PROMPT`，强制其若需给人类发消息，必须且只能将其包装为对 `send_message_to_user` 工具的 JSON 语法调用。

## LLM 幻觉根源深度分析 (Root Cause Analysis)

问题的直接原因在于唤醒时那次关键的 `send_message_to_user` 工具调用。
在抓获并解构了被系统丢弃的原始参数包包后，我们看到了如下错乱的 JSON：
```json
{"messages": [{"type": "plain", "url": "https://example.com/water-reminder.jpg"}]}
```

**幻觉逻辑链条断裂点**：
由于大模型本身的 “过度发散思维”（Over-reasoning），当它在后台被要求发送提醒喝水的信息时，它试图提升交互体验，凭空捏造了一张喝水表情包的网络图片，并塞入了名为 `url` 的键中。
然而，它在标记外层类型时，依然标注的是 `"type": "plain"`（纯文本类型），并遗漏了 `"type": "plain"` 下被旧代码严格依赖的必填键 `text`。这导致了严重的 schema 冲突。旧版引擎遇到确实的 `text` 参数后，当即以抛出 Python `Exception` 的形式崩溃，阻断了整个发送流程。

## 关键修复决策与防御性设计 (Implementation & Fixes)

鉴于 LLM 的工具调用必然带有不可测的幻觉性，针对 `send_message_to_user` 工具，我们实施了**强降级与宽容错**的修复策略组合：

**1. Prompt/Schema 侧的强约束（防患于未然）**：
在 `astrbot/core/astr_main_agent_resources.py` 中，将 `send_message_to_user` 内对于 `text` 参数的描述进行了大写强化警告：
`"description": "REQUIRED text content for \`plain\` type. MUST NOT BE EMPTY."`

**2. 核心底层的极限容错兼容（兜底 Fallback）**：
不再因为参数缺失而粗暴阻断引擎生命周期。如果代码发现 LLM 没有传 `text`，但发送了其他意想不到的乱码键（如 `url`, `content`, `message`），拦截器会将这层 JSON 字典内部所有的值拼接起来，强制转换为文本再行发送。这确保了哪怕是生成了假图片链接，也能化作纯文字到达用户的手机上。

代码实现概览：
```python
if msg_type == "plain":
    text = str(msg.get("text") or msg.get("content") or msg.get("message") or "").strip()
    if not text:
        # Fallback for hallucinated keys like 'url'
        text = " ".join([str(v) for k, v in msg.items() if k != "type"])
    if not text:
        return f"error: messages[{idx}].text is required for plain component."
    components.append(Comp.Plain(text=text.strip()))
```

## 总结
在没有人类对话流可供承接其自然语言输出时，强制 LLM 进行严苛的 JSON 工具组装本身就是发生大量幻觉的温床。在构建 Agent 后台静默任务机制时，提供充分的入参**宽容度与类型降级兜底**（Fallback）是保障系统稳健运行的唯一法则。

# 插件开发快速入门 (Plugin Development Quickstart)

*最后更新: 2026-02-18*

基于 AstrBot 官方文档及源码分析的插件开发指南。

## 1. 插件结构

一个最小的插件通常包含一个目录，目录中有一个 `main.py` 文件。

```text
data/plugins/my_plugin/
├── main.py          # 插件入口
├── metadata.yaml    # (可选) 元数据，推荐使用 @register 装饰器替代
└── requirements.txt # (可选) 依赖库
```

## 2. 最小实例

**文件**: `main.py`

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.star import Context, Star, register
from astrbot.api import logger

@register("helloworld", "author_name", "一个简单的 Hello World 插件", "1.0.0")
class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)
    
    # 注册指令: /helloworld
    @filter.command("helloworld")
    async def helloworld(self, event: AstrMessageEvent):
        '''这是一个 hello world 指令''' # 函数文档字符串会被用作指令描述
        user_name = event.get_sender_name()
        logger.info(f"收到 {user_name} 的指令")
        
        # 发送回复
        yield event.plain_result(f"Hello, {user_name}!")

    # (可选) 注册 LLM 工具
    # @llm_tool(name="my_tool")
    # async def my_tool(self, event: AstrMessageEvent, arg1: str): ...
```

## 3. 关键组件

### 3.1 Star 类 & Context
- 所有插件需继承 `astrbot.api.star.Star`。
- `__init__` 接收 `context: Context`，用于访问 AstrBot 核心功能（配置、日志、工具管理器等）。

### 3.2 注册 (@register)
用于定义插件元数据：ID (目录名), 作者, 描述, 版本。

### 3.3 事件处理器 (Handlers)
- `@filter.command("cmd")`: 监听 `/cmd` 指令。
- `@filter.on_message()`: 监听所有消息。
- `@llm_tool("tool_name")`: 注册为 LLM 可调用的工具 (Function Calling)。

## 4. 调试与部署
- 将插件目录放置在 `data/plugins/` 下。
- 重启 AstrBot 或使用热重载功能。
- 在控制台或日志中观察加载情况。

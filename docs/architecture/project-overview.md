# 项目总览

*最后更新: 2026-02-17*

## 简介
AstrBot 是一个模块化、多平台的 AI Agent 框架，旨在与各种即时通讯平台（QQ、Telegram、WeChat 等）和 LLM 提供商协同工作。

## 项目结构

### 根目录
- `astrbot/`: 核心 Python 后端应用程序。
- `dashboard/`: 基于 React/Vite 的 Web 管理界面。
- `he2emei/`: 项目特定文档和标准（例如 AI Agent 守则）。
- `desktop/`: 用于桌面部署的 Electron 封装。

### 核心架构 (`astrbot/core`)
核心逻辑位于 `astrbot/core`，采用模块化设计：

- **Platform (`platform/`)**:
  - 不同消息协议的适配器（例如 QQ 的 OneBot，Telegram Bot API）。
  - 处理消息的接收和发送。

- **Provider (`provider/`)**:
  - 各种 LLM 服务的接口（OpenAI, Gemini, DeepSeek 等）。
  - 管理 API 调用和响应处理。

- **Pipeline (`pipeline/`)**:
  - 编排消息处理流程。
  - 阶段包括：
    1. **Content Safety Check**: 过滤不当内容。
    2. **Preprocess**: 文本标准化等。
    3. **Process**: 核心逻辑执行（LLM 交互）。
    4. **Respond**: 将回复发送回平台。

- **Star 系统 (`star/`)**:
  - "Star" 充当插件/扩展系统。
  - 由 `star_manager.py` 管理。
  - 插件可以注册指令、事件处理器并扩展功能。

### Dashboard (`dashboard/`)
- 基于 Vite 构建的现代化 Web UI。
- 与后端 (`astrbot/api`) 通信以管理设置、插件和查看日志。

## 开发规范
- **守则**: 参见 [AI Agent 协作守则](../ai-agent-guidelines.md) 了解代码和文档标准。
- **提交**: 遵循 Conventional Commits 规范。

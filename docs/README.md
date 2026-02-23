# He2emei 文档

## 远程仓库配置 (Remote Repositories)
本项目的 Git 结构分离策略如下：
- **AstrBot 主项目** (`D:\Mount_Tai\AstrBot`)
  - `origin`: `git@github.com:he2emei/AstrBot.git` (用于推送自己的二开代码)
  - `upstream`: `https://github.com/AstrBotDevs/AstrBot.git` (用于同步官方原始代码)
- **He2emei 文档库** (`D:\Mount_Tai\AstrBot\he2emei`)
  - 从主项目中通过 `.gitignore` 排除独立管理。
  - `origin`: `git@github.com:he2emei/astrbotdocs.git` (用于专属文档同步)

## 架构 (Architecture)
- [项目总览](./architecture/project-overview.md) - 高层结构和组件分析。
- [消息生命周期详解](./architecture/message-lifecycle.md) - 从接收到 LLM 交互的完整流程深度解析。
- [主动型提醒机制与 LLM 幻觉深度解析](./architecture/2026-02-23-proactive-message-hallucination.md) - 定时任务异常排查及 Fallback 容错设计。

## 规范 (Standards)
- [AI Agent 协作守则](../ai-agent-guidelines.md) - AI Agent (Antigravity) 在本项目工作的规则。

## 入门 (Getting Started)
- [Windows 快速上手指南 (Windows Setup)](./getting-started/windows-setup.md) - Windows 环境下的安装与使用教程。
- [设备迁移指南](./getting-started/migration.md)
- [插件开发快速入门](./getting-started/plugin-development-quickstart.md)

*更多教程敬请期待...*

## 参考资料 (References)
- [AstrBot 官方文档](https://docs.astrbot.app/) - 核心机制与开发指南参考。
- [AstrBot 项目主页](https://github.com/AstrBotDevs/AstrBot) - 源码与 Issue 追踪。

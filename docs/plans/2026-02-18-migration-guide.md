# Enhanced Migration Guide Plan

**状态**: `进行中`
**创建日期**: 2026-02-18

## 背景 (Context)
用户要求提供更鲁棒、更全面的迁移方案。

## 计划 (Plan)
- [ ] 更新 `he2emei/docs/getting-started/migration.md`，彻底重构为以下结构：
    - **方案一：使用内置备份系统 (强烈推荐)**：
        - 介绍：利用 AstrBot Dashboard 自带的备份功能，生成标准 ZIP 包。
        - 优势：
            - **跨平台完美兼容**：自动处理路径分隔符 (Windows `\` vs Linux `/`)。
            - **数据库无关**：导出为 JSON 格式，避免 SQLite 二进制或锁问题。
            - **完整性**：包含插件、配置、知识库 (向量+元数据)、附件。
        - 步骤：
            1. 旧设备：Dashboard -> 设置 -> 备份 -> 导出。
            2. 新设备：安装全新 AstrBot -> 初始化 -> Dashboard -> 设置 -> 备份 -> 导入。
    - **方案二：Docker 容器迁移 (高级用户)**：
        - 适用于同一架构下的服务器迁移。
        - 步骤：`docker compose down` -> 打包 `data/` -> 传输 -> 解压 -> `docker compose up`。
        - 注意：需手动检查 `config/cmd_config.json` 中的绝对路径。
    - **方案三：手动文件复制 (不推荐)**：
        - 仅在无法访问 Dashboard 时的应急方案。
        - 必须排除 `__pycache__`, `.venv`, `*.pyc`。
        - 包含关于 Windows 到 Linux 的权限 (`chmod +x`) 和路径警告。

## 当前进展 (Progress)
- 已完成调研：确认 `astrbot.core.backup` 模块提供了完善的跨平台导出/导入逻辑。
- 确认内置备份包含插件和知识库，且处理了路径兼容性。
- 准备更新文档。

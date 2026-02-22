# Windows 快速上手指南

*最后更新: 2026-02-17*

本文档将指导您在 Windows 系统上从零开始初始化并运行 AstrBot 项目。

## 1. 环境准备 (Prerequisites)

在开始之前，请确保您的系统满足以下要求：

- **操作系统**: Windows 10 或 Windows 11
- **Python**: 建议安装 [Python 3.12](https://www.python.org/downloads/) 或更高版本。
- **Git**: [Git for Windows](https://git-scm.com/download/win) (如果尚未安装)

### 1.1 安装 uv (Python 包管理器)

本项目使用 `uv` 进行依赖管理，它比 pip 更快且更可靠。

打开 PowerShell (以管理员身份运行推荐)，执行以下命令安装：

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

安装完成后，关闭并重新打开 PowerShell 窗口，输入 `uv --version` 验证安装。

## 2. 初始化项目 (Initialization)

假设您已经下载了源码并位于项目目录 `d:\Project\AstrBot`。

### 2.1 安装依赖

在项目根目录下打开 PowerShell，运行：

```powershell
uv sync
```

该命令会自动创建虚拟环境并安装所有所需的 Python 依赖。

## 3. 运行项目 (Running)

### 3.1 启动 AstrBot 核心

在项目根目录下，运行：

```powershell
uv run main.py
```

启动成功后，您应该能看到控制台输出，提示 API Server 已启动（默认端口 6185）。

### 3.2 (可选) 启动 Dashboard WebUI

如果您需要图形化管理界面：

1.  **安装 Node.js**: 确保安装了 Node.js (建议 v18+)。
2.  **安装 pnpm**: `npm install -g pnpm`
3.  **启动 WebUI**:

```powershell
cd dashboard
pnpm install  # 仅首次需要
pnpm dev
```

访问 `http://localhost:3000` 即可进入管理后台。

## 4. 日常使用指南 (Daily Usage)

### 4.1 启动流程

每次开发或使用时：
1.  打开 PowerShell 进入项目目录。
2.  运行 `uv run main.py`。
3.  (可选) 新开窗口运行 Dashboard。

### 4.2 获取更新

如果项目代码有更新 (例如通过 `git pull`)，请务必运行：

```powershell
uv sync
```

以确保依赖与新代码匹配。

### 4.3 常用命令速查

| 任务 | 命令 |
| :--- | :--- |
| **启动核心** | `uv run main.py` |
| **同步依赖** | `uv sync` |
| **添加依赖** | `uv add <package>` |
| **运行测试** | `uv run pytest` |
| **格式化代码** | `uv run ruff format .` |

---

> [!TIP]
> 这是一个基于 AI Agent 的项目，您可以随时向 Antigravity 询问具体代码问题。

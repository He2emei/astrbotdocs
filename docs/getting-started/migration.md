# AstrBot 全面迁移指南

本文档提供 AstrBot 在不同场景下的数据迁移方案。为了保证数据的完整性和跨平台兼容性，我们强烈推荐使用 **内置备份系统**。

## 方案一：使用 Dashboard 内置备份 (强烈推荐)

这是最简单、最安全且兼容性最好的迁移方式。它能自动处理 Windows与Linux 之间的路径差异，并完整保留所有数据。

### 适用场景
*   Windows 迁移到 Linux (或反之)
*   本地环境迁移到服务器 Docker 环境
*   常规数据备份

### 备份包含内容
*   ✅ **所有数据库记录** (对话历史、记忆、统计数据等，导出为 JSON 格式)
*   ✅ **配置文件** (`cmd_config.json`)
*   ✅ **插件及数据** (包含 `plugins/` 和 `plugin_data/`)
*   ✅ **知识库** (包含向量索引、元数据和源文件)
*   ✅ **附件与素材**

### 操作步骤

#### 1. 导出备份 (旧设备)
1.  登录 AstrBot 管理面板 (Dashboard)。
2.  点击左侧菜单底部的 **设置 (Settings)**。
3.  滚动到 **系统 (System)** 区域，点击 **备份与恢复 (Backup)** 按钮。
4.  在弹窗中选择 **导出** 标签页，点击 **开始导出**。
5.  等待导出完成后，下载生成的 `.zip` 文件到本地。

#### 2. 导入恢复 (新设备)
1.  在新设备上完成 AstrBot 的全新安装并启动。
2.  登录新设备的 Dashboard。
3.  同样进入 **设置** -> **备份与恢复**。
4.  选择 **导入** 标签页。
5.  上传刚才下载的 `.zip` 文件。
6.  系统会自动检查版本兼容性。确认无误后，点击 **导入**。
7.  导入完成后，手动重启 AstrBot 服务以通过新配置生效。

---

## 方案二：Docker 容器迁移 (服务器首选)

如果您是在两台 Linux 服务器之间迁移，且都使用 Docker 部署，可以直接迁移数据卷。

1.  **停止服务 (旧设备)**：
    ```bash
    cd /path/to/astrbot
    docker compose down
    ```
2.  **打包数据**：
    通常数据存储在 `data` 目录。
    ```bash
    tar -czvf astrbot_data.tar.gz data/
    ```
3.  **传输与恢复 (新设备)**：
    将压缩包传输到新服务器，解压到对应目录，然后启动容器：
    ```bash
    tar -xzvf astrbot_data.tar.gz
    docker compose up -d
    ```

> [!WARNING]
> **路径检查**：如果从 Windows Docker 迁移到 Linux Docker，请务必检查 `data/cmd_config.json` 中是否存在硬编码的 Windows 路径（如 `D:\\...`），如有需手动修正。

---

## 方案三：手动文件复制 (应急方案)

**仅在无法访问 Dashboard 时的备选方案。** 直接复制文件容易出现权限和依赖问题，请谨慎操作。

### 1. 必须排除的文件
在打包 `data/` 目录时，**务必排除**以下内容：
*   ❌ `__pycache__/` (Python 字节码编译缓存)
*   ❌ `.venv/` (Python 虚拟环境，**严禁跨设备复制**)
*   ❌ `*.pyc` 文件

**推荐打包命令 (Linux/Mac)**:
```bash
tar --exclude='__pycache__' --exclude='*.pyc' --exclude='temp' -czvf astrbot_backup.tar.gz data/
```

### 2. 恢复后的关键步骤 (Windows -> Linux)

如果您从 Windows 手动复制文件到 Linux，必须修复权限和环境：

1.  **重新创建环境**：
    在新设备上运行 `uv sync` 或 `pip install -r requirements.txt` 重新安装依赖。
2.  **修复文件权限**：
    Windows 文件在 Linux 上可能失去执行权限。
    ```bash
    # 赋予所有者读写执行权限
    chmod -R 755 data/
    ```
3.  **安装系统依赖**：
    如果插件依赖非 Python 库 (如 `ffmpeg`), 请在 Linux 上通过 `apt` 或 `yum` 重新安装。

---

## 常见问题

### 导入时提示 "主版本不兼容" ?
AstrBot 为了数据安全，禁止跨主版本导入 (例如从 v3.x 导入到 v4.x)。
*   **解决**：请先升级旧设备的 AstrBot 到与新设备相同的主版本，然后再进行备份。

### 导入后插件无法加载？
*   **原因**：插件可能依赖特定的系统环境或二进制文件。
*   **解决**：尝试在 Dashboard 的插件管理页重新安装该插件，或者查看日志 (`docker logs` 或控制台输出) 用于定位缺失的依赖。

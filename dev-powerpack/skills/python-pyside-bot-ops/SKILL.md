---
name: python-pyside-bot-ops
description: Python + PySide6 桌面应用（如透明桌宠、系统监控面板）及 Docker + OneBot/NapCat/MaiBot 机器人排障与开发技能。在开发或维护 Python 桌面程序、打包 PyInstaller 或调试本地容器化 AI 机器人时触发。
---

# Python + PySide6 桌面开发与 AI 机器人运维指南

针对本机工作区中的 **PySide6 桌面应用 (`f:\workBench\dafeiyu`)** 与 **容器化 QQ AI 机器人 (`f:\workBench\qq-ai-bot`)**，遵循以下工程规范：

## 1. PySide6 透明桌面窗口与桌宠开发 (`dafeiyu`)
- **主线程 UI 响应性保护**：
  - 严禁在 Qt 主事件循环（GUI 线程）中同步执行耗时的网络请求（如调用大模型 API `requests.post`）或高负载硬件轮询（`psutil` / `pynvml`）。
  - 所有耗时 I/O 必须放到 `QThread` 或后台工作线程中，并通过 `Signal`（信号槽）安全地将结果传回主线程更新气泡或面板，防止桌宠动画卡顿或窗口“未响应”。
- **无边框置顶与鼠标穿透**：
  - 处理 `Qt.FramelessWindowHint`、`Qt.WindowStaysOnTopHint` 与 `Qt.WindowTransparentForInput`（鼠标穿透）状态切换时，确保系统托盘菜单（`QSystemTrayIcon`）始终留有可恢复入口，避免开启穿透后无法交互。
- **资源路径与 PyInstaller 打包 (`*.spec`)**：
  - 访问 `sprites/`、`icon.ico` 或 `config.json` 时，统一兼容源码运行目录与 PyInstaller 单目录/单文件冻结路径（`sys._MEIPASS` 或可执行文件所在目录）。

## 2. 容器化 AI 机器人与 OneBot/NapCat 调试 (`qq-ai-bot`)
- **配置与密钥安全**：
  - 修改 `model_config.toml`、`model_catalog.toml` 或 `docker-compose.yml` 时，严禁将明文 API Key 或 Token 提交到 Git 仓库（注意对照 `.env.example` 与 `.gitignore`）。
- **连通性四步排查法**：
  1. 检查容器运行状态：`docker compose ps`。
  2. 检查 NapCat 正向 WebSocket 服务状态：`docker logs --tail 100 maim-bot-napcat`，确认 `ws://napcat:3001` 已启用且 Token 一致。
  3. 检查 MaiBot 核心与 SnowLuma 适配器日志：`docker logs --tail 100 maim-bot-core`，确认适配器握手成功且大模型网关（如 `ServerCPA`）响应正常。
  4. 端口安全红线：本地管理端口（如 `6099` WebUI、`18001` MaiBot WebUI）在 `docker-compose.yml` 中保持绑定 `127.0.0.1`，防止局域网/公网未授权访问。

---
name: gemini-web-assistant
description: Delegate advisory queries, Google web research, second-opinion code reviews, log analysis, creative copy drafting, image inspection, or offline image generation to a locally running Gemini Web Bridge CLI instance (127.0.0.1:18765) at zero API cost. 当用户要求调用网页端 Gemini、问一下网页端、免费离线生图、省额度查资料、获取第二意见代码评审、润色文案或把长上下文只读分析外包给本地 Gemini Web Bridge 时触发。Do not use if the local bridge is offline unless the user asks to start it.
---

# Gemini Web Assistant (反重力 + 本地 Gemini 网页端零额度桥接技能)

使用本地运行的 **Gemini Web Bridge CLI**（`http://127.0.0.1:18765`）作为 Antigravity 的零 API 额度外部副脑，适合查资料、第二意见评审、长日志分析、文案润色、识图与离线生图。

## 基础配置

- 默认桥接目录 `GWB_ROOT`：`F:\workBench\gemini-web-bridge-cli`（可通过 `$env:GWB_ROOT` 覆盖）。
- 网页端生成的图片会自动落盘到：`F:\workBench\gemini-web-bridge-cli\media\`。
- 推荐隔离 Chrome 一键启动脚本：`F:\workBench\gemini-web-bridge-cli\一键启动-Chrome.cmd`（后台独立 `profiles\default` 实例，避免干扰日常浏览器）。

## Step 1：先探测本地桥接服务是否在线

发任何提示词前，先绕过代理检查 `http://127.0.0.1:18765/api/health`：

```powershell
curl.exe --noproxy '*' -fsS http://127.0.0.1:18765/api/health
```

- 正常返回应同时包含 `"ok": true` 与 `"extension_connected": true`。
- **若接口不可达或扩展未连接**：立即停止并提示用户先运行 `F:\workBench\gemini-web-bridge-cli\一键启动-Chrome.cmd`（切勿尝试自动替用户登录 Google 账号）。
- **扩展路由排查提示**：桥接服务会把请求发往当前连上 `/ws/extension` 的那个浏览器；若用户反馈请求跑进了日常 Chrome，提醒其停用日常 Chrome 里的 `Gemini Web Bridge` 扩展，只保留独立隔离 Chrome 中的扩展即可。

## Step 2：通过无头 CLI（`-p` + `--json`）调用

优先使用自带 CLI 的无头 JSON 模式，可直接拿到结构化的 `{"ok", "answer", "thoughts"}`，无需手动读取 `secrets.json`。

> **关键防卡死规则（Non-TTY stdin）**：`bridge/cli.py` 在 `not sys.stdin.isatty()` 时会阻塞执行 `sys.stdin.read()` 等待 EOF。在 Antigravity 的非交互终端（`run_command`）里，**必须**在命令前通过管道传入 `"" |`（或真实标准输入内容），否则进程会无限挂起！

**标准单次提问（Windows PowerShell）：**

```powershell
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new()
$gwb = if ($env:GWB_ROOT) { $env:GWB_ROOT } else { "F:\workBench\gemini-web-bridge-cli" }
"" | & "$gwb\venv\Scripts\python.exe" "$gwb\bridge\cli.py" -p "/raw 你的问题" --json
```

**将 Diff / 日志 / 代码片段通过 stdin 喂给网页端：**

```powershell
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new()
$gwb = if ($env:GWB_ROOT) { $env:GWB_ROOT } else { "F:\workBench\gemini-web-bridge-cli" }
git diff | & "$gwb\venv\Scripts\python.exe" "$gwb\bridge\cli.py" -p "Review this diff for edge cases and regressions" --json
```

## 常用提示词前缀

- **联网搜索（带来源引用）**：`/web <查询内容>`（走 Gemini 原生 Google Search，绕过 MCP）。
- **纯对话 / 文案润色 / 离线生图**：`/raw <提示词>`（跳过 MCP 工具调用，响应最快）。
- **本地图片识别 / 审图**：在提示词中附带 `@img:"F:\absolute\path\to\image.png"`。

## 备选：本地 OpenAI 兼容回环接口

若脚本或工具需要直接走 HTTP，可请求 `POST http://127.0.0.1:18765/v1/chat/completions`：
- Header：`Authorization: Bearer <$GWB_ROOT\secrets.json 中的 bridge_token>`
- Body：`{"model": "gemini-web", "stream": false, "messages": [{"role": "user", "content": "..."}]}`

## 红线与护栏

- **严禁外发敏感信息**：喂入日志或文件前，必须剔除 API Key、密码、Cookie、Token 与 `.env` 内容。
- **保持人工节奏**：仅用于高价值单次咨询、评审、查资料或生图，禁止高频死循环或批量爬取。
- **结果仅作参考**：网页端给出的代码、事实或文案必须经本地验证（如单测、`typecheck`、文案门禁）后才可落盘。
- **严格限于开发期（Dev-Only）**：绝不可把 `127.0.0.1:18765` 接入任何客户端游戏或线上业务运行时代码。

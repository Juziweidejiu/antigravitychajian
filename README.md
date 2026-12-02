# Antigravity 自定义开发插件集

本仓库收录跨项目通用的 Antigravity 自定义开发插件与工程规范套件，用于本地备份、团队同步与多机部署。

## 收录插件

| 插件目录 | 版本 | 说明 |
| :--- | :---: | :--- |
| [`agile-harness-flow`](./agile-harness-flow) | `1.2.0` | 跨项目轻主控 + 四角色（`role-designer` / `role-dev` / `role-qa` / `role-fixer`）极速省上下文研发调度协议，含需求转换与 AI 波次排期、防断流切片粒度上限、止损重拆原则与 `harness-init` 新项目初始化技能。 |
| [`dev-powerpack`](./dev-powerpack) | `1.1.0` | 本地开发提效套件：整合 Karpathy 编程行为准则、Superpowers（TDD / 系统化 Debug / 交付前证据验收）、本地 Gemini 网页端零额度桥接助手（`gemini-web-assistant`）与通用技术栈专项技能（TypeScript/React/PixiJS、Python/PySide6/Docker）。 |

## 本地启用方式

将本仓库中的插件目录复制（或创建目录联接 `mklink /J`）到 Antigravity 全局插件配置目录即可生效：

- **Windows**：`%USERPROFILE%\.gemini\config\plugins\`
- **macOS / Linux**：`~/.gemini/config/plugins/`

```powershell
# Windows 目录联接示例（推荐，仓库更新即实时生效）
cmd /c mklink /J "%USERPROFILE%\.gemini\config\plugins\agile-harness-flow" "F:\workBench\antigravitychajian\agile-harness-flow"
cmd /c mklink /J "%USERPROFILE%\.gemini\config\plugins\dev-powerpack" "F:\workBench\antigravitychajian\dev-powerpack"
```

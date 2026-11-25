---
name: harness-init
description: 为零配置新项目或小项目一键初始化符合 Engineering Harness 规范的基础开发文档（支持 Lite 极简 2 文件档与 Full 完整 5 文件档，自动探测技术栈与验证命令）。
---

# Harness Init · 新项目工程基线一键初始化技能

当用户希望给一个零配置的新项目/小项目建立规范的 AI 协作开发基线（Engineering Harness）时执行本流程。

## 第一步：自动探测项目技术栈（1 秒只读探查）
扫描项目根目录，识别：
1. **已有规范**：检查是否已存在 `AGENTS.md`、`TODO.md`、`docs/engineering/`（**绝对不覆盖**已有内容，仅提示可增量补齐）。
2. **语言与工具链**：
   - `package.json`（Node / TypeScript / React / Vite / Next.js）→ 提取 `dev`、`build`、`test`、`typecheck`、`lint` 脚本；
   - `pyproject.toml` / `requirements.txt`（Python / PySide6 / FastAPI）→ 预设 `pytest`、`ruff`；
   - `Cargo.toml`（Rust）→ 预设 `cargo test`、`cargo clippy`；
   - `go.mod`（Go）→ 预设 `go test ./...`；
   - 空目录/未知栈 → 使用通用占位命令。

## 第二步：向用户展示初始化档位选择（确认前不写文件）
使用 `ask_question` 或清晰选项让用户拍板 2 件事：
1. **选择 Harness 档位**：
   - **Lite 极简档（推荐小项目/原型，2 个文件）**：
     - `AGENTS.md`（≤ 35 行：项目定位、自动填好的快测/全测命令、Scope Lock 与防乱码红线）
     - `TODO.md`（任务追踪与 `FIX-xxx` 缺陷合一单表）
   - **Full 完整档（推荐中大型多模块工程，5 个文件）**：
     - `AGENTS.md`（项目总规与 Harness 入口）
     - `TODO.md`（权威任务与缺陷台账）
     - `docs/engineering/HARNESS_AND_BASELINE.md`（Scope Lock、先复用后新建、防回归红线与分层验证口径）
     - `docs/engineering/CODE_REGISTRY.md`（公共组件/Hook/工具登记表，防重复造轮子）
     - `docs/engineering/CURRENT_SPRINT.md`（硬限 ≤ 100 行的当前迭代 Dev/QA 接力棒）
2. **（仅 Full 档可选）是否附带零依赖 `scripts/check-scope.mjs` 变更范围核对脚本**（默认**不强绑 `pre-commit`** 避免拖慢小步提交，按需手动调用）。

## 第三步：按确认档位生成文件
- 严格使用 `write_file`（UTF-8 无 BOM），严禁覆盖已存在且非空的用户文档。
- 若用户勾选了 `check-scope` 脚本，从本技能同级目录 `resources/check-scope-template.mjs` 读取模板并写入目标项目的 `scripts/check-scope.mjs`。
- 生成完成后输出文件清单链接，并提示用户可直接用 `agile-orchestrator` 开始第一项任务。

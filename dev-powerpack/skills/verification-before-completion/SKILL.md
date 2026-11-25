---
name: verification-before-completion
description: 源自 obra/superpowers 的交付前证据化验收技能。在准备向用户宣布“修复完成”、“功能已实现”或准备提交代码前触发，杜绝“盲目自信交付”。
---

# 交付前证据化验收 (Verification Before Completion)

**核心原则：没有当前轮次的真实运行输出作为证据，绝不声称“已完成”或“已修好”。**

## 强制验收四步法

1. **识别项目的权威验证命令**：
   - 检查项目根目录的 `package.json`、`Makefile`、`pyproject.toml` 或启动脚本。
   - 例如在包含完整门禁的前端/游戏项目中，检查 `npm run verify:fast` 或 `npm run verify`（包含 `tsc`、`oxlint`、架构门禁、命名门禁、Vitest 与 Playwright）。
   - 在 Python / Docker 项目中，检查语法编译（`python -m py_compile`）、单元测试或容器健康状态（`docker compose ps` / `docker logs`）。

2. **执行最新一轮完整检查**：
   - 注意：**修改代码之前的通过记录不算数**。哪怕最后只改了一行注释或一个变量名，也必须在最后一次编辑之后重新运行验证命令。

3. **逐行核对退出码与输出日志**：
   - 确认命令退出码为 `0`。
   - 检查输出中是否有被吞掉的 Warning、跳过（Skipped）的关键测试或运行时 `console.error`。

4. **在回复中附上真实验证结果**：
   - 向用户汇报完成情况时，明确说明运行了哪些检查命令、通过了多少项测试，做到有据可查。

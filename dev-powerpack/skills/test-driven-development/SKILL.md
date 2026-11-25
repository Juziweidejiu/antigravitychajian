---
name: test-driven-development
description: 源自 obra/superpowers 的严格测试驱动开发 (TDD) 技能。当开发新功能、编写核心算法/引擎逻辑、修复 Bug 或重构代码时触发，强制执行 Red-Green-Refactor 循环。
---

# 测试驱动开发 (Test-Driven Development: RED-GREEN-REFACTOR)

无论是 TypeScript 游戏引擎仿真（Vitest / Playwright）还是 Python 核心逻辑（pytest / unittest），编写高可靠代码都应遵循 **RED → GREEN → REFACTOR** 循环。

## 核心工作流

### 1. RED（编写一个必败的最小测试）
- 在编写任何生产实现代码之前，先针对目标行为或待修 Bug 编写一个清晰、聚焦的自动化测试。
- **运行该测试并亲眼确认它失败**：
  - 它必须因为“功能尚未实现”或“Bug 确实存在”而失败（AssertionError），而不是因为语法错误或环境配置错误而失败。
  - 如果测试在未写实现前就通过了，说明测试写错了或没有测到真实路径。

### 2. GREEN（编写刚好让测试通过的最简代码）
- 编写能使上述测试变为通过（Green）的**最简生产代码**。
- 在这一步不要提前做过度的架构美化或顺手写尚未被测试覆盖的分支。
- 运行测试命令（如 `npm run test:unit` 或 `pytest`），确认测试真正通过。

### 3. REFACTOR（在绿灯保护下重构清理）
- 仅在测试全部通过（Green）的前提下，清理重复代码、改善变量命名、优化结构。
- 每做一步重构，立即重跑测试，确保始终保持全绿状态。

## 适用场景与工具映射
- **TypeScript / Web / 游戏引擎项目**：
  - 纯逻辑与确定性仿真层：使用 `vitest run` 或 `jest` 进行毫秒级快速单测循环。
  - 界面与跨层交互：使用 `playwright test` 验证真实浏览器渲染与交互。
- **Python 项目（桌面端 / 服务端 / 自动化脚本）**：
  - 将 UI（如 PySide6 窗口）与数据预处理/业务逻辑解耦，使用 `pytest` 或 `unittest` 对纯函数与配置解析逻辑编写独立的单元测试验证。

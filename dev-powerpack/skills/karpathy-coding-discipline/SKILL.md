---
name: karpathy-coding-discipline
description: 基于 Andrej Karpathy 编程洞察的代码变更深度自检技能。当进行复杂功能开发、架构调整、重构，或用户要求“按 Karpathy 准则检查/写代码”、“保持最小改动”时触发。
---

# Karpathy 编程纪律与变更自检 (Karpathy Coding Discipline)

本技能源自 GitHub 热门开源仓库 `andrej-karpathy-skills`，旨在消除 AI 编程中最常见的四大反模式：**盲目假设、过度抽象、范围蔓延、未验先交**。

## 执行清单

### 阶段 1：动手前的假设剥离 (Pre-Flight Assumption Check)
1. **列出已知事实 vs 假设**：将已通过源码确认的事实与自己的推测严格区分。
2. **最小范围界定**：明确列出本次预计修改的文件清单。如果一个简单需求预计触碰超过 5 个文件，停下来重新审视是否有更直接的解法。

### 阶段 2：外科手术式实现 (Surgical Implementation)
1. **拒绝投机性抽象**：
   - 仅出现 1~2 次的逻辑直接内联编写，不抽公共 helper 或基类。
   - 不添加未要求的配置项、Feature Flag 或兜底兼容层。
2. **零噪音 Diff**：
   - 不改动无关函数的缩进、引号、import 顺序或注释。
   - 保持项目原有的代码风格与命名习惯。

### 阶段 3：提交前 Diff 审计 (Pre-Delivery Diff Audit)
完成编码后，必须对照 `git diff` 自问以下 4 个问题：
1. Diff 中的每一行改动是否都是解决用户需求所**绝对必需**的？
2. 是否有任何被意外修改的无关代码或被误删的注释？
3. 是否引入了可以用更直白代码替代的复杂抽象？
4. 是否已经运行过项目的真实检查命令（如 `npm run verify`、`vitest`、`pytest` 等）并确认通过？

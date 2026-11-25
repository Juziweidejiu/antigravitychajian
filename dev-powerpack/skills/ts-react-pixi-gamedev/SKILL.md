---
name: ts-react-pixi-gamedev
description: TypeScript + React 19 + PixiJS 8 + Zustand + Tailwind CSS v4 专项开发与性能优化技能。在开发 Web 游戏、Canvas/WebGL 渲染、前端 HUD 状态同步或处理高频动画循环时触发。
---

# TypeScript + React 19 + PixiJS 8 + Zustand 高性能架构指南

针对采用 **逻辑引擎层 (Pure TS) + 渲染层 (PixiJS 8) + 外围 UI 层 (React 19 + Zustand + Tailwind v4)** 架构的项目（如 `d:\gameproject`），严格遵循以下最佳实践：

## 1. 逻辑、渲染与 UI 三层边界解耦
- **确定性仿真引擎 (Pure Engine)**：
  - 保持纯 TypeScript 实现，零 DOM / React / PixiJS 依赖，以便在 Node.js 环境（如数值平衡模拟脚本 `sim_balance.mjs` 或 Vitest）中高速无头运行。
  - 所有随机性与时间步进必须通过注入的 PRNG 和固定步长逻辑时钟驱动，严禁直接调用 `Math.random()` 或 `Date.now()`。
- **高频 Canvas 渲染层 (PixiJS 8)**：
  - 使用 PixiJS v8 最新异步初始化与渲染管线 API（`await app.init(...)`）。
  - 高频创建与销毁的视觉元素（伤害飘字 `BitmapText`、受击特效、投射物、棋盘高亮格）必须使用 **对象池 (`ObjectPool`)** 复用，避免每帧触发 GC 卡顿。
  - 组件卸载或场景切换时，显式销毁未复用的 Texture / Container 并清理 Ticker 监听，防止显存与内存泄漏。
- **低频外围 HUD 层 (React 19 + Zustand)**：
  - 严禁让 60FPS 的引擎 Tick 直接逐帧触发 React 组件重渲染。
  - React HUD 与战报面板应通过节流（如 200ms~250ms 快照同步）或细粒度 Zustand Selector (`useStore(s => s.specificField)`) 订阅状态变化。

## 2. Tailwind CSS v4 与主题规范
- 优先使用 CSS-first 的 `@theme` 设计令牌（Design Tokens）统一管理颜色、字体与间距，避免在组件中硬编码散落的十六进制色值。
- 图标统一使用语义化矢量图标库（如 `lucide-react`），保持不同分辨率与缩放比下的清晰度与对齐一致性。

## 3. 自动化验证闭环
- 逻辑层改动优先通过 `vitest run` 与 `tsc --noEmit` 验证。
- 涉及 PixiJS 8 Canvas 尺寸自适应、图层遮挡或 HUD 交互的改动，结合 Playwright 或内置浏览器在 `1280×720` 与 `1920×1080` 多视口下检查渲染表现，确保零 `console.error` 与零 `pageerror`。

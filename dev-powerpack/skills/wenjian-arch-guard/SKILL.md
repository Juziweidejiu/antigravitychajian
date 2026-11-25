---
name: wenjian-arch-guard
description: 编写或修改《问剑三岔口》src/ 代码与文案时自动生效的架构与命名红线守卫。
---

# 《问剑三岔口》架构与文案红线守卫

1. **三层严格解耦**：
   - `src/engine/`：纯 TypeScript 逻辑与 50ms 固定步长仿真。绝对禁止 import React、DOM、PixiJS、`window` 或 `indexedDB`；禁止裸调 `Math.random()` 与 `Date.now()`（必须使用注入的 PRNG 与逻辑时钟）。
   - `src/renderer/`：PixiJS 8 独立渲染层（`BattleStageScene`、`WorldMapScene`、`ObjectPool`）。飘字使用 `BitmapText` + 对象池，严禁用 React DOM 渲染六边形棋盘或战斗棋子。
   - `src/ui/`：React 19 + Tailwind CSS v4 外围界面。战场 HUD 与战报必须通过 250ms 节流读取引擎快照，严禁逐帧触发 React 重渲染。
2. **UI 与资产规范**：
   - 图标统一使用 `lucide-react`，禁止使用 Emoji 充当按钮或状态图标。
   - 颜色一律引用 `src/index.css` 中定义的宣纸黄铜 `@theme` 变量（`pz-page / pz-sunken / pz-raised / pz-ink / pz-brass / pz-wine`）。
   - 图片唯一路径契约见 `docs/14_ART_ASSETS_AND_PIPELINE.md`：`public/art/{portraits|chibi|items|materials|map|stages}/<id>.webp`；Q 版与建筑统一使用 `(0.5, 0.92)` 脚底锚点。
   - `src/config/artManifest.ts` 是资产 ID 唯一事实来源；`ArtRegistry` 按动态模型 → 静态资产 → 程序化占位的顺序加载，缺图静默回落并缓存 404。
   - 资产入库必须通过 `node scripts/import_assets.mjs --src artResources/batch_<x>` 校验名称、尺寸、Alpha 与体积红线，禁止绕过校验直接散放文件。
3. **命名门禁与 Windows 防坑**：
   - 严格遵守 `docs/02_TEXT_NAMING_GATES.md`（L0 零豁免；L2 原著专名须登记 `src/config/namingWhitelist.ts`）。
   - 严禁使用 PowerShell 重定向或 `Get-Content/Set-Content` 修改含中文文件。
   - 提交前必跑 `npm run verify`（涉及数值/招式/羁绊改动加跑 `node scripts/sim_balance.mjs`）。

---
name: wenjian-visual-verify
description: 完成《问剑三岔口》UI、水墨沙盘大地图或六边形战场渲染任务后，使用 Playwright 进行可视化与交互自测。
---

# 《问剑三岔口》Playwright 视觉与交互自测流程

1. 启动本地开发服务器：`npm run dev`（使用项目固定端口）。
2. 通过 `playwright` MCP 访问对应调试入口：
   - 开局 4 问答：`?scene=opening`
   - 城镇工坊：`?scene=town&b=guild|smith|tavern|infirmary|sect`
   - 六边形战场沙盒：`?scene=battle&preset=1v2|4v4|8v8`
   - 水墨沙盘大地图：`?scene=map`
   - 名册 / 残卷树 / 剧本：`?scene=roster` / `?scene=scroll` / `?scene=story`
3. 强制验收项：
   - 控制台 `console.error` 与未捕获 `pageerror` 为 0。
   - 缺图占位正常回落，无 404 死循环请求。
   - PixiJS 8 Canvas 尺寸正常、无黑屏，且未遮挡外围 React HUD。
   - 在 1280×720 与 1920×1080 视口下布局无溢出、无文字重叠。

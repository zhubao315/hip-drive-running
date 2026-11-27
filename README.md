# 送髋跑 · hip-drive-running

静态内容站：把《无伤跑法2》到《短跨力学》等 4 本书里的送髋技术整理成一条可阅读的路径（原理 → 传导 → 应用 → 边界）。

- 站点：https://zhubao315.github.io/hip-drive-running/
- 源码形态：单文件 `index.html`（无构建步骤）
- 状态：原型 / 内容页，最近推送 2026-09-14
- 质量门禁：`.github/workflows/ci.yml` 在 push / PR 时运行 `node scripts/check-static.mjs`，校验入口的 lang / title / description / viewport 与本地链接

## 本地检查

```bash
node scripts/check-static.mjs
```

本项目不使用 AI 生成的用户数据，也不收集访问者信息。内容观点归属原书作者，本站只做结构化整理与索引。

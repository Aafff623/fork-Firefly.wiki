# Contributing

本页只做**入口**，不复制仓库治理正文（避免 Wiki 与 `docs/` 双写漂移）。

## 先读这些

| 文档 | 用途 |
|---|---|
| [`AGENTS.md`](https://github.com/Aafff623/fork-Firefly/blob/master/AGENTS.md) | Agent / 协作者硬约束、技能表、发文双路径 |
| [`CONTEXT.md`](https://github.com/Aafff623/fork-Firefly/blob/master/CONTEXT.md) | 领域事实、技术栈、术语 |
| [`docs/agents/workflow.md`](https://github.com/Aafff623/fork-Firefly/blob/master/docs/agents/workflow.md) | 任务流与交付闭环 |
| [`docs/adr/`](https://github.com/Aafff623/fork-Firefly/tree/master/docs/adr) | 已定架构决策（Waline、本地音乐等） |
| [`CONTRIBUTING.md`](https://github.com/Aafff623/fork-Firefly/blob/master/CONTRIBUTING.md) | 若存在上游/仓内贡献说明 |

## 改代码时记住

- KISS / 外科手术式修改；大功能先走 PRD 门禁（见 AGENTS）
- 优先改 `src/config` 与 `src/content`，慎动 `Layout.astro` / `MainGridLayout.astro`
- 多 agent 并行工作区：别误伤他人在制品；不随便杀共享 dev server
- 许可证：保留 Firefly / Fuwari 相关 MIT 与版权声明义务

## 本 Wiki 怎么改

- 草稿可本地编辑；推送到 `fork-Firefly.wiki.git` 需维护者确认
- 默认 Wiki **没有** PR 审稿流（除非另建同步仓）
- 长篇决策请改主仓 `docs/`，Wiki 只链过去

回到 [Home](Home)

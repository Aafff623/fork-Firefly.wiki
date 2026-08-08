# Dynamic-and-Timeline

| 页面 | 路径 | 内容 |
|---|---|---|
| 动态 | `/dynamic/` | `src/content/dynamic/` 碎碎念；可接 Memos |
| 时间线/归档 | `/timeline/` | 文章时间线；旧 `/archive/*` 308 到此（见 `vercel.json`） |

## 配置

- 开关：`siteConfig.pages.dynamic`
- 细项：`src/config/dynamicConfig.ts`（分页、定位 `location` / `ipGeo` 等以现行为准）
- 出厂说明：`docs/official/04-页面配置/动态.md`

## 新建动态

```bash
pnpm new-d
# 或
pnpm new-dynamic
```

站主 Agent 流水线另有 `dynamic-post` 等技能 — 见仓库 `AGENTS.md`，Wiki 不复制正文。

## 与「最新动态」侧栏

侧栏 widget（如 `dynamic` / `dynamicNav`）读同一内容源；开关在 `sidebarConfig`。见 [Sidebar-Widgets](Sidebar-Widgets)。

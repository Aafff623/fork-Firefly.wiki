# Search-Pagefind

站内全文搜索用 **Pagefind**（构建期索引），不是运行时爬站。

官方文档无独立「搜索」专章；导航搜索开关见 `navBarConfig` / 官方导航栏篇。

## 访客入口

| 入口 | 说明 |
|---|---|
| 导航栏搜索 | 懒加载 `pagefind.js`（生产构建后） |
| `/search/` | 高级搜索页（若启用） |

## 开发 vs 生产

| 环境 | 行为 |
|---|---|
| `pnpm dev` | 索引通常不完整或能力有限 — **预期如此** |
| `pnpm build` | 链末 `pagefind --site dist` 生成 `dist/pagefind/` |

文章页需带 Pagefind 标记（主题已在帖子模板处理 `data-pagefind-body` 等）；自定义页面若要被搜到，需同样接入。

## 相关配置

- 导航搜索：`navBarConfig` / 搜索相关 config
- 构建：`package.json` → `pnpm build`

排障见 [FAQ](FAQ)。

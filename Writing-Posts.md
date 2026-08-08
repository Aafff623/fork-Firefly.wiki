# Writing-Posts

文章进 Content Collections，不是随便丢 Markdown。

**出厂长文**（FM 全表、KaTeX/Mermaid/admonition/MDX）：本地 `docs/official/01-入门/编写文章.md`。  
下面只写 **本站增量** 与易踩坑；通用语法以官方篇为准。对照总表：[Official-Docs-Map](Official-Docs-Map)。

## 内容落点

| 集合 | 路径 | 用途 |
|---|---|---|
| `posts` | `src/content/posts/<slug>/` | 博客文章（md/mdx） |
| `_draftbox` | `src/content/posts/_draftbox/<slug>/` | **本地草稿箱**（gitignore，不 push） |
| `dynamic` | `src/content/dynamic/` | 动态 / 碎碎念 |
| `spec` | `src/content/spec/` | About / Friends 等特殊页片段 |

脚手架：

```bash
pnpm new-post <slug>
pnpm new-d   # 动态
```

## Frontmatter（文章）

必填常见项：`title`、`published`。  
常用可选：`draft`、`tags`、`category`、`collections`、`pinned`、`password`、`comment` 等。  
以 `src/content.config.ts` schema 为准。

### 分类

`category` 要用站点词表里的桶（如「指南」「前端开发」「Agentic Coding」等），不要凡 AI 相关就塞 `Agentic Coding`。新建分类先和站主确认。详见仓库 `CONTEXT.md`。

### 合集

人工策展登记在 `src/config/collectionsConfig.ts`；文章 FM：

```yaml
collections: [some-slug]
```

支持一级 / 二级（`parent`）。总览页只展示一级；二级挂在一级详情下。

### 标题情绪点缀

列表卡上的 emoji / 颜文字是**展示层**（`title-mood`），**不要**写进 frontmatter `title`。

## 草稿箱 vs `draft: true`

| | 草稿箱 `_draftbox/` | 主题 demo `draft: true` |
|---|---|---|
| Git | **忽略正文，不 push** | 可入库 |
| 本地 | `pnpm dev` 可打开 `/posts/<slug>/` | 按主题规则藏生产列表 |
| 线上 | 远端无文件 → 构建无此文 | 随仓库走 |
| 出箱 | 迁到 `posts/<slug>/`，按需 `draft: false` | — |

箱内帖必须 `draft: true`。用户说「草稿 / 先本地调试」→ 进箱；说「可以发了」→ 出箱。

## 渲染注意

- 正文说明性冒号优先用**全角** `：`（半角 `:` 偶发被当成 HTML 标签解析；时间戳写成 `13：06` 或代码形式）
- 附件卡语法：`::note{file="notes/xxx.md"}`（文件在 `public/` 下）— 与 Docusaurus 的 `:::note` **不是**同一套
- Mermaid 正文流程图**默认横版**（`flowchart LR`）；PlantUML / Wiki Link 等见 `src/plugins/`

## 发文流水线（站主 / Agent）

按素材来源分支（细则在 [`AGENTS.md`](https://github.com/Aafff623/fork-Firefly/blob/master/AGENTS.md) · [`docs/agents/workflow.md`](https://github.com/Aafff623/fork-Firefly/blob/master/docs/agents/workflow.md)，此处不复制全文）：

| 路径 | 源 | 技能链 |
|---|---|---|
| 甲 | 固定 Obsidian vault | `ob2blog` → `site-cascade` |
| 乙 | 会话 / 调研 / **BibiGPT 导出原料** | `knowledge-extract` → `knowledge-output` →（出箱后）`site-cascade` |

### 乙路径 · BibiGPT 原料（本站增量）

- 网页会员粘贴链接总结 → 吃 **Plus 会员额度**；MCP / API Key 另计 credits，默认别用 MCP「省粘贴」去烧 API。
- BibiGPT 输出当**高保真阅读材料**，不是终稿：Agent 须用工具搜证（版本号、上下文窗口、「官方承认」等），再提炼。
- 来源模块 ID：`session` / `paste-md` / `bibigpt` / `mixed` — 见仓库 `knowledge-extract/references/source-modules.md`。
- **`bibigpt` 源默认进草稿箱**本地预览；你说「可以发了 / 出箱」再迁正式 `posts/<slug>/` 并 cascade。
- `category` 仍须对照 `CONTEXT.md` 词表确认后再写盘。

收尾级联会更新动态、统计、分类标签、热力图等。空壳脚手架 `pnpm new-post` 仍可用。

下一步：[Deploy-Vercel](Deploy-Vercel) · [Configuration-Overview](Configuration-Overview) · [Dynamic-and-Timeline](Dynamic-and-Timeline)

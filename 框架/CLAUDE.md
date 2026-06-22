# [你的知识库名称]

Mode: generic
Purpose: [一句话描述这个 vault 的主题/用途]
Owner: [你的名字]
Created: [YYYY-MM-DD]

---

## Structure

```
vault/
├── raw/                 # Layer 1: 不可变源文档 (AI 只读)
│   ├── articles/        #   网页文章 / 博客 / 剪藏
│   ├── papers/          #   论文 / 白皮书 / PDF
│   └── transcripts/     #   视频 / 播客 / 会议转录
├── wiki/                # Layer 2: AI 维护的知识库
│   ├── index.md         #   全局索引
│   ├── log.md           #   操作日志 (append-only)
│   ├── hot.md           #   热缓存 (~500 words)
│   ├── overview.md      #   vault 总览
│   ├── sources/         #   每个 raw 源的摘要页
│   ├── concepts/        #   概念 / 模式 / 框架
│   ├── entities/        #   人 / 组织 / 产品 / 工具
│   ├── syntheses/       #   综合产出
│   ├── comparisons/     #   并列对比分析
│   └── meta/            #   仪表盘 / lint 报告
├── assets/              # 配图资源
├── _templates/          # Templater 模板
├── .vault-meta/         # 元配置 (mode.json)
└── CLAUDE.md            # Layer 3: schema (本文件)
```

raw 层按**资料类型**组织,原主题信息通过 frontmatter `tags` 标记。

---

## Conventions

- 所有 wiki 笔记带 YAML frontmatter,**完整字段参考 `_templates/<type>.md`**。最低限度必含:`type, status, created, updated, tags`。
- Wikilinks 用 `[[Note Name]]` 格式。
- `wiki/index.md` 是全局目录,每次 ingest / archive 都要更新。
- `wiki/log.md` 是 append-only 操作日志。**Log 行首必须用** `## [YYYY-MM-DD] {ingest|query|archive|lint|migrate} | <description>` **格式**。
- `wiki/hot.md` 是 ~500 词的热缓存,每次 ingest / 重要 query / 会话结束后**整体覆盖更新**。
- 日期格式:`YYYY-MM-DD`。Updated 反映内容最后变动时间。
- 对话里引用 wiki 文章用相对 vault 根的路径(例如 `wiki/concepts/xxx.md`)。

---

## Page Conventions

新建任何 wiki 页前,**先读取 `_templates/<type>.md` 作为 frontmatter schema 参考**:

| 页面类型 | 模板 | 输出目录 | 文件名格式 |
|---|---|---|---|
| Source 摘要 | `_templates/source.md` | `wiki/sources/` | `summary-<slug>.md` |
| Concept 概念 | `_templates/concept.md` | `wiki/concepts/` | `<concept-slug>.md` |
| Entity 实体 | `_templates/entity.md` | `wiki/entities/` | `<entity-slug>.md` |
| Synthesis 综合 | `_templates/synthesis.md` | `wiki/syntheses/` | `<synthesis-slug>.md` |
| Comparison 对比 | `_templates/comparison.md` | `wiki/comparisons/` | `<comparison-slug>.md` |

**Slug 规则**:中文保留,空格/标点替换为 `-`,转小写。

---

## Safety Rules

硬约束,无例外:

- **NEVER** 修改 `raw/` 下任何文件的内容或文件名。raw 里有错 → 在 wiki 文章里标注 `> [!warning] source contains error`,**不改 raw**。
- **NEVER** 删除 wiki 页面。废弃 → 在 frontmatter 加 `status: archived`。
- **ALWAYS** 在每次 ingest / archive / lint 后更新 `wiki/index.md` 和 `wiki/log.md`。
- 不确定某条信息的可信度 → 设 `confidence: low`。
- 新建的概念/实体页必须**至少关联 1 个已有页**,避免孤岛。

---

## Operations

路由根据用户说什么:

| 用户说 | 操作 |
|---|---|
| "存到素材库" / "放到 raw" / "存为素材" | **Store 存储** |
| "摄入" / "ingest" / "加到 wiki" | **Ingest 摄入** |
| "我知道啥关于 X" / "wiki 里有没有 Y" / "对比 A 和 B" | **Query 查询** |
| "存下来" / "归档到 wiki" (跟在 Query 后) | **Archive 归档** |
| "lint wiki" / "体检" / "wiki 有啥问题" | **Lint 体检** |

### Store 存储

当用户说"存到素材库"或"放到 raw"时:

1. **存素材到 raw 层**
   - 把源文件复制到 `raw/<articles|papers|transcripts>/`
   - 如果有明确主题,在 raw 下新建子文件夹(如 `raw/mcphub/`)
   - 文件名保持原样或起描述性名

2. **更新操作日志**
   - 追加 `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] store | <文件名>
   - Source: raw/<主题>/<file>
   - Status: 已存储,待摄入
   ```

3. **询问用户**
   - "已存到 raw/<主题>/xxx.md。是否需要摄入到 wiki?"

### Ingest

当用户说"摄入 XXX"时:

1. **确认素材位置**
   - 如果素材已在 raw/,直接读取
   - 如果素材不在,先询问:"素材不在 raw 中,是否需要先存储?"

2. **读完素材后,先和用户对齐 3-5 条 key takeaways**(等用户确认后再继续)。
3. 参考 `_templates/source.md` 在 `wiki/sources/` 创建源摘要页。
4. 提取概念/实体/对比落到对应子目录:
   - 同一核心论点 + 已有页 → **合并**
   - 全新概念 → **新建**
   - 跨多个主题 → 落在最相关的子目录,加 "See Also" 交叉引用
5. **事实冲突**:用 Obsidian callout 显式标注:
   ```markdown
   > [!contradiction] 与 [[source-A]] 冲突
   > - [[source-A]] 说: ...
   > - 本源说: ...
   > - 暂判定: ...(或保留两说)
   ```
6. **级联更新**受影响文章的 Updated 日期。
7. 更新 `wiki/index.md`。
8. 追加 `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | <主文章标题>
   - Source: raw/<type>/<file>
   - Created: <new pages>
   - Updated: <cascaded pages>
   - Contradictions: <none | flagged in [[page]]>
   ```
9. 覆盖更新 `wiki/hot.md`。

> **单源应触达 5-15 个 wiki 页**。如果只动了 1-2 个页面,说明素材提炼得不够深,或者 vault 还太空。

### Query

1. 先读 `wiki/hot.md`(~500 词)。
2. 不够再读 `wiki/index.md`。
3. 还不够再读相关具体页。
4. 合成答案,优先引用 wiki 内容,其次才用 AI 训练知识。
5. 引用用 wikilink `[[页面名]]`。
6. **默认只在对话里答,不写文件**。

**例外 — 用户说 "存下来" / "归档到 wiki":**
1. 把答案写进 `wiki/syntheses/`。
2. 更新 index.md,摘要前缀加 `[Archived]`。
3. 追加 log.md。
4. 覆盖更新 hot.md。

### Lint

**确定性检查(尽量自动修):**
- `wiki/index.md` ↔ 实际文件一致性
- wiki 内部 wikilink 失效
- See Also 链接缺失或指向已删文件

**启发式检查(只报告,不自动改):**
- 跨文章事实矛盾
- 新素材让旧论点过时
- 孤岛页面(没人引用)
- 反复被提及但没独立页面的概念

**完成后追加 log.md:**
```
## [YYYY-MM-DD] lint | <N> issues found, <M> auto-fixed
```

报告输出到 `wiki/meta/lint-<YYYY-MM-DD>.md`。

---

## Cross-Project Referencing

其他 Claude Code 项目想引用本 vault,在那边的 CLAUDE.md 加:

```markdown
## Wiki Knowledge Base
Path: [本 vault 的绝对路径]

需要本项目以外的上下文时:
1. 先读 wiki/hot.md (~500 词)
2. 不够再读 wiki/index.md
3. 还需要再读具体页
```

---

## Mode-Specific Notes

当前 mode = **generic**。无额外约束。
若将来切换到 LYT / PARA / Zettelkasten,修改 `.vault-meta/mode.json` 并调整目录/模板。

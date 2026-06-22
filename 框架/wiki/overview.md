---
type: meta
title: "Vault Overview"
updated: [YYYY-MM-DD]
---

# Vault Overview

## Domain
[一句话描述你的知识库主题]

## Mode
`generic`。配置见 `.vault-meta/mode.json`。

## Layout

```
vault/
├── raw/{articles,papers,transcripts}/
├── wiki/{sources,concepts,entities,syntheses,comparisons,meta}/
├── wiki/{index.md,log.md,hot.md,overview.md}
├── assets/
├── _templates/
├── .vault-meta/mode.json
└── CLAUDE.md
```

## Conventions
- raw 层不可变,AI 只读。
- raw 按资料类型分,主题以 frontmatter tags 标记。
- wiki 内部链接用 `[[Note Name]]`。
- 所有 wiki 笔记带 YAML frontmatter。
- index.md / log.md / hot.md 每次操作都维护。

## Operations
- **Ingest**:说 "摄入 [filename]"
- **Query**:直接问问题
- **Archive**:说 "存下来"
- **Lint**:说 "lint wiki"

## History
- [YYYY-MM-DD]:初始化 vault。

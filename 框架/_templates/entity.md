<%*
const title = await tp.system.prompt("Entity 名称");
const entityType = await tp.system.suggester(
  ["person", "company", "product", "org", "repo"],
  ["person", "company", "product", "org", "repo"]
);
const slug = title.toLowerCase().replace(/[^\w一-龥]+/g, "-").replace(/^-|-$/g, "");
await tp.file.rename(slug);
%>---
type: entity
entity_type: <% entityType %>
title: "<% title %>"
aliases: []
sources: []
related: []
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
cluster: ""
contradictions: []
open_questions: []
tags: [entity, <% entityType %>]
status: draft
---

# <% title %>

## Snapshot
_1-2 句快速介绍这个实体_

## Background
_背景、来历、当前状态_

## Key Facts
- _关键事实 1_
- _关键事实 2_

## Relationships
- 关联实体:[[Related Entity]]
- 关联概念:[[Related Concept]]
- 关联项目/产品:[[Related Product]]

## Sources
- [[summary-source-slug]]

## Open Questions
- _需要进一步查证的问题_

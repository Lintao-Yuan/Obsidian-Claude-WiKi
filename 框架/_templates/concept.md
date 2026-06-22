<%*
const title = await tp.system.prompt("Concept 名称");
const slug = title.toLowerCase().replace(/[^\w一-龥]+/g, "-").replace(/^-|-$/g, "");
await tp.file.rename(slug);
%>---
type: concept
title: "<% title %>"
aliases: []
sources: []
related: []
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
confidence: medium
cluster: ""
cluster_role: member
tags: [concept]
status: draft
---

# <% title %>

## Definition
_对该概念的定义,1-3 句_

## Why It Matters
_为什么这个概念重要,在什么场景下用_

## Key Properties
- _性质 1_
- _性质 2_

## Examples
- _示例 1_
- _示例 2_

## Related
- [[Related Concept 1]]
- [[Related Entity 1]]

## Sources
- [[summary-source-slug]]

## Open Questions
- _未解决的问题_

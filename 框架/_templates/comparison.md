<%*
const title = await tp.system.prompt("Comparison 标题(如 X vs Y)");
const slug = title.toLowerCase().replace(/[^\w一-龥]+/g, "-").replace(/^-|-$/g, "");
await tp.file.rename(slug);
%>---
type: comparison
title: "<% title %>"
sources: []
related: []
filed_from_query: true
date: <% tp.date.now("YYYY-MM-DD") %>
tags: [comparison]
status: draft
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
---

# <% title %>

## Subjects
- A:[[Entity A]] / [[Concept A]]
- B:[[Entity B]] / [[Concept B]]

## At a Glance

| 维度 | A | B |
|---|---|---|
| 核心定位 |  |  |
| 适用场景 |  |  |
| 优势 |  |  |
| 限制 |  |  |
| 成本 |  |  |

## Detailed Comparison
### 维度 1
- A:_..._
- B:_..._

### 维度 2
- A:_..._
- B:_..._

## When to Choose Which
- 选 A 当 _..._
- 选 B 当 _..._

## Sources
- [[summary-source-A]]
- [[summary-source-B]]

## See Also
- [[Concept A]]
- [[Concept B]]

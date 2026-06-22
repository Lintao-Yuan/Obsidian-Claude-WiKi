<%*
const title = await tp.system.prompt("Synthesis 标题");
const slug = title.toLowerCase().replace(/[^\w一-龥]+/g, "-").replace(/^-|-$/g, "");
await tp.file.rename(slug);
%>---
type: synthesis
title: "<% title %>"
sources: []
related: []
filed_from_query: true
date: <% tp.date.now("YYYY-MM-DD") %>
tags: [synthesis]
status: draft
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
---

# <% title %>

## Question
_这篇综合页回答什么问题?_

## Answer / Argument
_主结论,先抛后证_

## Evidence
### 来源 1:[[summary-source-A]]
- _要点_

### 来源 2:[[summary-source-B]]
- _要点_

## Cross-Reference
- 与 [[Concept A]] 的关系:_..._
- 与 [[Entity B]] 的关系:_..._
- 与已有综合 [[Other Synthesis]] 的差异:_..._

## Open Questions
- _还没回答的问题_

## See Also
- [[Related Page 1]]
- [[Related Page 2]]

<%*
const title = await tp.system.prompt("Source 标题");
const slug = title.toLowerCase().replace(/[^\w一-龥]+/g, "-").replace(/^-|-$/g, "");
await tp.file.rename(`summary-${slug}`);
%>---
type: source
title: "<% title %>"
slug: summary-<% slug %>
source_file: "raw/articles/<% await tp.system.prompt('原始文件相对路径(raw/...)') %>"
author: "<% await tp.system.prompt('作者(可空)') %>"
date_published: <% await tp.system.prompt('原文发布日期 YYYY-MM-DD(可空)') %>
date_ingested: <% tp.date.now("YYYY-MM-DD") %>
key_claims: []
related: []
confidence: medium
tags: [source]
status: draft
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
---

# <% title %>

## TL;DR
_3-5 句核心总结_

## Key Claims
- _关键观点 1_
- _关键观点 2_
- _关键观点 3_

## Notable Quotes
> _原文金句,verbatim,带页码或时间戳_

## Linked Entities & Concepts
- [[Entity Name]]
- [[Concept Name]]

## Source Metadata
- Original: `raw/articles/<file>`
- Date: <% tp.date.now("YYYY-MM-DD") %>
- Ingest method: manual / web-clipper / pdf

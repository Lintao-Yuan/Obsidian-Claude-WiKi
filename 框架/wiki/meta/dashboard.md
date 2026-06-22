---
type: meta
title: "Vault Dashboard"
updated: 2026-05-28
---

# Vault Dashboard

> Dataview 主仪表盘。需要安装 **Dataview** 插件后才能渲染。

---

## 📊 总体统计

```dataview
TABLE WITHOUT ID
  length(rows) AS "总数"
FROM "wiki"
WHERE type
GROUP BY type
SORT type ASC
```

---

## 📥 最近 Ingest(按 created 倒序,Top 10)

```dataview
TABLE
  type AS "类型",
  created AS "创建",
  updated AS "更新",
  confidence AS "可信度"
FROM "wiki"
WHERE created AND type != "meta"
SORT created DESC
LIMIT 10
```

---

## 🔥 最近 Updated(Top 10)

```dataview
TABLE
  type AS "类型",
  updated AS "最后更新",
  status AS "状态"
FROM "wiki"
WHERE updated AND type != "meta"
SORT updated DESC
LIMIT 10
```

---

## 📚 Sources(资料摘要)

```dataview
TABLE
  author AS "作者",
  date_published AS "原文日期",
  date_ingested AS "录入日期",
  confidence AS "可信度"
FROM "wiki/sources"
SORT date_ingested DESC
```

---

## 🧠 Concepts(概念页)

```dataview
TABLE
  cluster AS "Cluster",
  cluster_role AS "角色",
  length(sources) AS "源数",
  length(related) AS "关联数",
  confidence AS "可信度"
FROM "wiki/concepts"
SORT cluster ASC, updated DESC
```

---

## 👤 Entities(实体页)

```dataview
TABLE
  entity_type AS "类型",
  length(sources) AS "源数",
  length(open_questions) AS "待解决问题"
FROM "wiki/entities"
SORT entity_type ASC, updated DESC
```

---

## 🔬 Syntheses(综合分析)

```dataview
TABLE
  date AS "生成日期",
  length(sources) AS "引用源数",
  status AS "状态"
FROM "wiki/syntheses"
SORT date DESC
```

---

## ⚖️ Comparisons(对比分析)

```dataview
TABLE
  date AS "对比日期",
  length(sources) AS "引用源数"
FROM "wiki/comparisons"
SORT date DESC
```

---

## ⚠️ 健康检查:Draft 状态页面

```dataview
TABLE
  type AS "类型",
  updated AS "最后更新"
FROM "wiki"
WHERE status = "draft" AND type != "meta"
SORT updated ASC
```

---

## ⚠️ 健康检查:低可信度页面

```dataview
TABLE
  type AS "类型",
  confidence AS "可信度",
  updated AS "最后更新"
FROM "wiki"
WHERE confidence = "low"
SORT updated DESC
```

---

## ⚠️ 健康检查:孤儿候选(无 related)

```dataview
TABLE
  type AS "类型",
  updated AS "最后更新"
FROM "wiki"
WHERE type != "meta" AND (!related OR length(related) = 0)
SORT updated ASC
```

---

## 📋 备注

- 此仪表盘需要 **Dataview** 插件(社区插件市场搜索安装)
- 备选方案:`dashboard.base`(Bases 原生数据库视图,Obsidian v1.9.10+)
- 仪表盘按 `wiki/` 下各子目录的 frontmatter 实时聚合,**无需手工维护**
- 新加的页面只要带 frontmatter `type` 字段就会自动出现在表格里

---
name: obsidian-wiki
version: 1.0.0
description: 管理任意 Obsidian 知识库（LLM Wiki），通过读取目标 vault 的 CLAUDE.md 来执行操作，实现通用化
triggers:
  - 知识库
  - WiKi
  - 存到素材库
  - 放到 raw
  - 存为素材
  - 摄入
  - ingest
  - 摄入 wiki
  - 摄入知识库
  - 查询 wiki
  - 查询知识库
  - wiki 里有没有
  - 对比
  - 归档到 wiki
  - 存到 wiki
  - wiki 体检
  - lint wiki
  - wiki 有问题
  - wiki 操作
---

# Obsidian Wiki 知识库管理 Skill

此 Skill 管理任意 Obsidian 知识库（LLM Wiki 模式），**通过读取目标 vault 的 CLAUDE.md 来执行操作**，实现通用化。

---

## 核心设计理念

**不硬编码操作流程**，而是：
1. 找到目标 vault
2. 读取 vault 里的 `CLAUDE.md`
3. 执行 CLAUDE.md 中定义的操作

这样不同 vault 可以有不同的操作规则，skill 都能适配。

---

## 操作路由

根据用户说的话，判断操作类型：

| 用户说 | 操作 |
|--------|------|
| "存到素材库" / "放到 raw" / "存为素材" | **Store** |
| "摄入" / "ingest" / "加到 wiki" | **Ingest** |
| "查询" / "query" / "wiki 里有没有" / "对比" | **Query** |
| "归档" / "archive" / "存到 wiki" | **Archive** |
| "lint" / "体检" / "wiki 有问题" | **Lint** |

---

## 步骤一：确定目标 Vault

### 方式 1：用户直接指定路径

用户在说操作时直接给出路径：
- "摄入 d:/wiki/xxx.md 到我的知识库"
- "查一下 e:/我的wiki 里关于 XXX 的内容"
- "帮我 lint f:/另一个wiki"

### 方式 2：从用户根目录读取配置

在用户根目录（如 `C:\Users\用户名\`）查找配置文件 `.vault-wiki.json`：

配置文件格式：
```json
{
  "WIKI_PATH": "wiki仓库地址"
}
```

这样配置放在用户根目录，所有项目都可以共用这个 wiki 配置，实现跨项目使用。

### 方式 3：查找当前目录的 wiki

如果用户在某个 vault 相关的目录工作，尝试识别 vault 路径。

---

## 优先级总结

Skill 查找 wiki 路径的优先级（从高到低）：

1. **用户直接指定**（方式 1）
2. **用户根目录的配置文件**（方式 2）- `C:\Users\用户名\.vault-wiki.json`
3. **自动识别**（方式 3）

---

## 步骤二：读取 Vault 的 CLAUDE.md

找到目标 vault 后，**首要操作是读取它的 CLAUDE.md**：

1. 读取 `vault/CLAUDE.md`
2. 解析其中的定义：
   - Structure（目录结构）
   - Conventions（约定）
   - Operations（操作流程）
   - 模板位置
   - 安全规则

**CLAUDE.md 是 source of truth**，所有操作都遵循它的定义。

---

## 步骤三：执行操作

根据 Vault 的 CLAUDE.md 中定义的 Operation 执行：

### Store 存储

当用户说"存到素材库"或"放到 raw"时：

1. 按 CLAUDE.md 中 Store 部分的流程执行
2. 存素材到 raw 层（支持按主题新建子文件夹）
3. 更新 log.md，标记为"已存储,待摄入"
4. 询问用户是否需要摄入

### Ingest 摄入

1. 按 CLAUDE.md 中 Ingest 部分的流程执行
2. 先和用户对齐 key takeaways
3. 创建对应类型的页面
4. 更新 index.md、log.md、hot.md

### Query 查询

1. 按 CLAUDE.md 中 Query 部分的流程执行
2. 先读 hot.md → index.md → 具体页面
3. 综合回答，附带引用

### Archive 归档

1. 按 CLAUDE.md 中 Archive 部分的流程执行
2. 写入 syntheses/
3. 更新索引和日志

### Lint 体检

1. 按 CLAUDE.md 中 Lint 部分的流程执行
2. 执行确定性检查
3. 报告启发式检查结果

---

## 模板读取

创建新页面时，按 Vault 的CLAUDE.md 中定义的模板位置读取：

```
CLAUDE.md 通常定义：
- _templates/source.md
- _templates/concept.md
- _templates/entity.md
- _templates/synthesis.md
- _templates/comparison.md
```

---

## 安全规则

遵循目标 vault 的 CLAUDE.md 中定义的安全规则。如果没有定义，使用默认规则：

1. **NEVER** 修改 `raw/` 下任何文件的内容或文件名
2. **NEVER** 删除 wiki 页面（用 archived 状态替代）
3. 每次操作后更新 index.md 和 log.md
4. 不确定的信息设 `confidence: low`
5. 新页面必须至少关联 1 个已有页面

---

## 输出格式

操作完成后，告诉用户：

1. **执行了什么操作**
2. **创建/修改了哪些文件**
3. **下一步建议**

示例：
> 已完成摄入。
> - 创建：wiki/sources/summary-xxx.md, wiki/concepts/yyy.md
> - 更新：wiki/index.md, wiki/log.md
> - 你可以问我："wiki 里关于 zzz 的内容是什么？"

---

## 常见问题

**Q: 用户没有指定 vault 路径怎么办？**
A: 
1. 在当前目录查找 `.vault-wiki.json` 或 `.obsidian.json`
2. 检查环境变量 WIKI_PATH
3. 询问用户："请告诉我知识库的路径，或者你之前用的是什么路径？"

**Q: 如何配置 wiki 路径？**
A: 在用户根目录（如 `C:\Users\Lintao.Yuan\`）创建 `.vault-wiki.json` 文件：
```json
{
  "WIKI_PATH": "你的wiki仓库地址"
}
```
这样 skill 会自动读取这个配置，实现跨项目使用。

**Q: 目标 vault 没有 CLAUDE.md 怎么办？**
A: 使用标准 LLM Wiki 操作流程（就是我们推广文档里定义的 4 大操作），并建议用户配置 CLAUDE.md。

**Q: 不同 vault 有不同的操作流程怎么办？**
A: 没问题，skill 会读取每个 vault 自己的 CLAUDE.md，按它的定义执行。每个 vault 可以有自己的规则。

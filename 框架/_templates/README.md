# Templater 模板使用说明

本目录存放 5 个 Obsidian Templater 模板,用于快速创建标准化的 wiki 页面。

## 启用 Templater 插件

1. Obsidian → 设置 → 社区插件 → 浏览
2. 搜索 **Templater** 并安装、启用
3. 设置 → Templater:
   - **Template folder location**: `_templates`
   - **Trigger Templater on new file creation**: ✅ 开启
4. (推荐)绑定快捷键:**Open Insert Template modal** → `Ctrl+Shift+T`

## 5 个模板对应 5 类页面

| 模板 | 用于 | 输出到 | 文件名格式 |
|---|---|---|---|
| `source.md` | 原始资料摘要 | `wiki/sources/` | `summary-<slug>.md` |
| `concept.md` | 概念/框架/方法论 | `wiki/concepts/` | `<concept-slug>.md` |
| `entity.md` | 人/公司/产品/仓库 | `wiki/entities/` | `<entity-slug>.md` |
| `synthesis.md` | 综合分析 / Query 归档 | `wiki/syntheses/` | `<synthesis-slug>.md` |
| `comparison.md` | 并列对比 | `wiki/comparisons/` | `<comparison-slug>.md` |

## 怎么用

### 方式 1:Templater 快捷键
1. 在目标目录(比如 `wiki/concepts/`)下新建一个空文件
2. 按 `Ctrl+Shift+T` 弹出模板列表
3. 选对应模板,跟着 prompt 输入信息
4. 文件自动重命名 + frontmatter 自动填好

### 方式 2:命令面板
1. `Ctrl+P` → 输入 "Templater: Create new note from template"
2. 选模板 → 选输出目录

### 方式 3:让 Claude Code 用
Claude Code **不需要**走 Templater——它会直接读这些模板的 **frontmatter schema** 作为参考,在 ingest 时直接生成符合格式的文件。

## Frontmatter 字段说明

所有模板共享的基础字段:
- `type`:页面类型(source / concept / entity / synthesis / comparison)
- `tags`:Obsidian 标签数组
- `status`:`draft | reviewed | archived`
- `created` / `updated`:日期(YYYY-MM-DD)

特殊字段:
- `confidence`:`high | medium | low` — 这条信息的可信度
- `cluster` / `cluster_role`:概念集群归属(参考 ScrapingArt 蓝图)
- `contradictions` / `open_questions`:实体页未解决问题

## 修改模板

直接编辑这里的 `.md` 文件。Templater 语法:
- `<% tp.date.now("YYYY-MM-DD") %>` — 当前日期
- `<% tp.system.prompt("提示") %>` — 弹窗输入
- `<% tp.system.suggester(显示数组, 值数组) %>` — 下拉选择
- `<%* ... %>` — JavaScript 块(用于重命名等逻辑)

完整文档:[Templater Docs](https://silentvoid13.github.io/Templater/)

# LLM Wiki 框架使用说明

> 基于 Karpathy LLM Wiki 模式和现有开源实现整理出的可复用框架。
> 适用于：使用 AI 助手 + Obsidian 搭建个人或团队知识库。

---

## 一、框架是什么

这是一个**空白 Obsidian vault 模板**——已经配好了目录结构、AI 规则、模板、仪表盘、CSS,但**不含任何内容**。

你拿到后只需做 3 件事:
1. 改 CLAUDE.md 顶部的名称/用途/Owner
2. 用 Obsidian 打开这个文件夹
3. 开始 ingest 你的第一篇文档

---

## 二、适用场景

| 场景 | 举例 |
|---|---|
| 个人知识管理 | 技术博客/论文/播客摘要持续积累 |
| 公司内部文档库 | 把飞书/Confluence/内部 wiki 沉淀为本地可查知识 |
| 项目研究 | 竞品分析/技术选型/深度调研 |
| 读书笔记 | 边读边积累,交叉引用自动建 |
| 团队 wiki | 会议纪要/客户访谈/产品文档 |

---

## 三、前置条件

| 工具 | 安装方式 | 必须? |
|---|---|---|
| **Obsidian** | [obsidian.md/download](https://obsidian.md/download) | ✅ |
| **Claude Code CLI** | `npm install -g @anthropic-ai/claude-code` | ✅ |
| **Node.js 18+** | [nodejs.org](https://nodejs.org) | ✅ |
| **Git** | 系统自带或 [git-scm.com](https://git-scm.com) | 强烈推荐 |
| **Obsidian Templater 插件** | Obsidian 社区插件市场 | 推荐 |
| **Obsidian Dataview 插件** | Obsidian 社区插件市场 | 推荐 |

---

## 四、快速开始(10 分钟)

### Step 1:复制框架

```powershell
# 把框架文件夹复制到你想放 vault 的位置,改个名
Copy-Item -Path "./框架" -Destination "D:\你的路径\你的vault名" -Recurse
```

或者手动复制文件夹,改名即可。

### Step 2:修改 CLAUDE.md 顶部(3 行)

打开 `CLAUDE.md`,把前 4 行的占位符改成你的:

```markdown
# 我的 AI 学习笔记          ← 改成你的知识库名
Mode: generic
Purpose: 收集 AI/ML 领域文章和论文   ← 改成你的主题
Owner: 张三                  ← 改成你的名字
Created: 2026-05-29          ← 改成今天日期
```

### Step 3:修改系统文件里的占位符

| 文件 | 要改的 | 改成什么 |
|---|---|---|
| `wiki/hot.md` | `[YYYY-MM-DD]` / `[填写你的主题]` | 今天日期 / 你的主题 |
| `wiki/overview.md` | `[一句话描述...]` / `[YYYY-MM-DD]` | 你的主题 / 今天日期 |
| `.vault-meta/mode.json` | `[YYYY-MM-DD]` | 今天日期 |

### Step 4:用 Obsidian 打开

```
Obsidian → 管理库 → 打开文件夹作为库 → 选你的 vault 文件夹
```

### Step 5:启用插件

1. 设置 → 第三方插件 → 关闭安全模式
2. 浏览 → 装 **Templater** + **Dataview**
3. Templater 设置 → Template folder location = `_templates`
4. 重启 Obsidian(让 CSS 颜色生效)

### Step 6:初始化 Git

```powershell
cd "你的vault路径"
git init
git add -A
git commit -m "初始化知识库"
```

### Step 7:第一次 ingest

1. 把一篇文章/文档放到 `raw/articles/`
2. 终端:`cd 你的vault路径` → `claude`
3. 说:`摄入 raw/articles/你的文件.md`
4. 跟 AI 对齐 takeaways → 确认 → 看文件生成

**到这里你就跑通了。**

---

## 五、框架目录结构说明

```
框架/
├── CLAUDE.md              ← AI 工作手册(改顶部 4 行即可用)
├── .gitignore             ← Git 忽略文件
│
├── raw/                   ← Layer 1: 原始素材(AI 只读不改)
│   ├── articles/          ←   网页/博客/剪藏
│   ├── papers/            ←   论文/PDF/白皮书
│   └── transcripts/       ←   视频字幕/播客/会议纪要
│
├── wiki/                  ← Layer 2: AI 维护的知识库
│   ├── index.md           ←   全局目录(每次 ingest 必更新)
│   ├── log.md             ←   操作日志(append-only)
│   ├── hot.md             ←   热缓存(~500 词,session 开始先读)
│   ├── overview.md        ←   vault 总览
│   ├── sources/           ←   摘要页(1 raw 文件 = 1 摘要页)
│   ├── concepts/          ←   概念/方法/框架
│   ├── entities/          ←   人/公司/工具/产品
│   ├── syntheses/         ←   综合产出(Query 归档)
│   ├── comparisons/       ←   对比分析
│   └── meta/              ←   仪表盘 + lint 报告
│       ├── dashboard.md   ←     Dataview 版仪表盘
│       └── dashboard.base ←     Bases 版仪表盘
│
├── assets/                ← 图片/附件
│
├── _templates/            ← Templater 模板(5 种页面 + README)
│   ├── source.md
│   ├── concept.md
│   ├── entity.md
│   ├── synthesis.md
│   ├── comparison.md
│   └── README.md
│
├── .vault-meta/
│   └── mode.json          ← 方法论模式配置(generic/LYT/PARA/Zettelkasten)
│
├── .claude/               ← Claude Code 项目级配置(可选)
│   ├── agents/
│   ├── commands/
│   └── skills/
│
└── .obsidian/             ← Obsidian 应用配置
    ├── appearance.json    ←   已启用 vault-colors
    ├── snippets/
    │   └── vault-colors.css  ← 文件管理器颜色编码
    └── (其他 obsidian 配置)
```

---

## 六、核心概念

### 三层架构(Karpathy LLM Wiki 模式)

| 层 | 目录 | 所有者 | 职责 |
|---|---|---|---|
| **Layer 1** | `raw/` | 人(只写) | 原始素材,不可变,AI 只读 |
| **Layer 2** | `wiki/` | AI(读写) | 编译后的知识,AI 维护 |
| **Layer 3** | `CLAUDE.md` | 人+AI(共同演化) | 规则手册,控制 AI 行为 |

### 4 大操作

| 操作 | 触发词 | 做什么 |
|---|---|---|
| **Ingest** | "摄入 xxx" / "ingest 这个" | 读源 → 对齐 → 建摘要 → 提取概念/实体 → 更新索引 |
| **Query** | "wiki 里关于 X" / 直接提问 | 读 hot → index → 具体页 → 综合回答(带引用) |
| **Archive** | "存下来" | 把好答案写进 wiki/syntheses/ |
| **Lint** | "lint wiki" / "体检" | 找孤儿页/死链/矛盾,输出报告 |

### hot.md 热缓存机制

**作用**:~500 词的"会话开机摘要",AI 每次启动先读它,省 Token。
**更新时机**:每次 ingest / 重要 query / 会话结束后整体覆盖。
**信息流**:`hot.md`(秒读) → `index.md`(定位) → 具体页(深读)

### 复利效应

- 第 1 篇 ingest:建大量新页(~15 个)
- 第 2 篇 ingest(同主题):主要是 **MERGE 已有页**(更新 sources 字段、补充段落),少量新建
- 提问后说"存下来":答案归档为 synthesis 页,下次能被引用
- **知识库越用越厚,而非越用越乱**

---

## 七、日常使用工作流

### 每天(5 分钟)

```
1. 看到好文章 → Web Clipper / 手动存到 raw/articles/
2. cd vault → claude
3. "摄入 raw/articles/xxx.md"
4. 看 AI 给的 takeaways → 确认
5. done
```

### 随时提问

```
"我的 wiki 里关于 X 是什么?"
"对比 A 和 B"
"根据我的 wiki 总结一下 Y"
→ 好答案:"存下来"
```

### 每周(2 分钟)

```
"lint wiki"
→ 看报告,决定要不要修
```

---

## 八、进阶功能

### 1. Obsidian Web Clipper(一键剪藏)
Chrome 商店搜 "Obsidian Web Clipper",设置保存路径为 `raw/articles/`。
剪藏后按 `Ctrl+Shift+D` 下载图片到本地。

### 2. Claudian 插件(侧边栏 AI)
不想用命令行的人:装 Claudian 插件,把 Claude Code 嵌入 Obsidian 侧边栏。
安装方法:BRAT → `https://github.com/YishenTu/claudian`

### 3. 公司内部文档标记
公司资料统一在 frontmatter 加 `confidentiality: internal`。
仪表盘可以按此字段过滤。

### 4. doc-reference 模式(导航页处理)
飞书/Confluence 的"入口页"(目录性质):
- 入口页建 1 个 source 摘要
- 所有子文档链接建 entity(entity_type: doc-reference)
- 子文档导出后再正式 ingest,doc-reference 页升级为 source

### 5. Git 版本管理
```powershell
git add -A && git commit -m "ingest 第 N 篇"
```
好处:AI 改错了 → `git diff` 看改了啥 → `git checkout` 回滚。

---

## 九、注意事项

### 前 10 篇 ingest 必须一篇一篇来
早期分类错误会污染后续所有内容。逐篇看 AI 的分类是否合理,不满意就纠正。

### CLAUDE.md 不要写太长
起步 ~130 行(框架默认),随实际踩坑迭代加规则。超过 200 行建议精简。

### raw/ 绝对不能删
即使 ingest 完了也不能删。它是"事实层",wiki 出错时要靠原文仲裁。

### 改了 CLAUDE.md 要重启 Claude Code
CLAUDE.md 只在 session 启动时读一次。改完后 `/exit` → 重新 `claude`。

### 文件名避免特殊字符
`/ : ? * " < > |` 以及零宽字符都不要出现在文件名里。
中文可以,空格用 `-` 替代。

---

## 十、文件清单

| 文件 | 状态 | 说明 |
|---|---|---|
| `CLAUDE.md` | **需改 4 行** | AI 规则手册,改顶部名称/用途/Owner/日期 |
| `wiki/index.md` | 空(只有标题) | AI 自动填充 |
| `wiki/log.md` | 空(只有标题) | AI 自动追加 |
| `wiki/hot.md` | **需改占位符** | 改日期和主题描述 |
| `wiki/overview.md` | **需改占位符** | 改 Domain 和日期 |
| `.vault-meta/mode.json` | **需改日期** | 改 set_at |
| `_templates/*.md` | 直接可用 | 5 种页面模板 |
| `wiki/meta/dashboard.md` | 直接可用 | Dataview 仪表盘(装插件后生效) |
| `wiki/meta/dashboard.base` | 直接可用 | Bases 仪表盘(Obsidian v1.9.10+) |
| `.obsidian/snippets/vault-colors.css` | 直接可用 | 文件管理器颜色 |
| `.obsidian/appearance.json` | 直接可用 | 已启用 CSS |
| `.gitignore` | 直接可用 | 排除 workspace.json 等 |
| `raw/` `wiki/` `assets/` | 空目录 | 等你放内容 |

---

## 十一、常见问题

**Q:我能用 DeepSeek / GLM / Kimi 代替 Claude 吗?**
A:可以。在终端设置环境变量:
```bash
export ANTHROPIC_API_KEY=你的key
export ANTHROPIC_BASE_URL=你的反代地址
export ANTHROPIC_MODEL=模型名
```
CLAUDE.md 的规则对所有兼容 Anthropic API 的模型都生效。

**Q:我同事也想用,怎么给他?**
A:把这个框架文件夹发给他,让他改 CLAUDE.md 顶部 4 行就能用。

**Q:我之前已经有 Obsidian vault 了,能迁移吗?**
A:可以。把你已有的笔记放到 `raw/articles/`,然后逐篇 ingest。旧笔记变成 raw 素材,AI 帮你重新编译成结构化 wiki。

**Q:vault 能放多少文章?**
A:Karpathy 验证 ~100 篇/40 万字规模下 plain markdown 比 RAG 更可靠。超过 200 篇可以考虑加 [qmd](https://github.com/tobi/qmd) 语义搜索。

**Q:每次 ingest 花多长时间?**
A:首次约 3-7 分钟(建大量新页),后续约 2-4 分钟(以 MERGE 为主)。

**Q:我不想用 Obsidian 只用 VS Code 行吗?**
A:可以。这套框架的核心是 `CLAUDE.md + raw/ + wiki/` 三层结构,跟编辑器无关。只是 Obsidian 的图谱视图/双链/dashboard 是额外的可视化加持。

---

## 十二、参考资料

- [Karpathy LLM Wiki 原文 Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — 一切源头
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) — 5.6k stars 的旗舰实现
- [ScrapingArt/Karpathy-LLM-Wiki-Stack](https://github.com/ScrapingArt/Karpathy-LLM-Wiki-Stack) — 最详细的技术蓝图
- [obsidian-ai-orange-book](https://github.com/alchaincyf/obsidian-ai-orange-book) — 花叔的中文开源教程

---

*本框架用于公开发布，已去除明显的本地环境和内部路径信息。你可以按自己的场景继续修改。*

[English](#cochrane-library-skills-for-claude-code) | [简体中文](#cochrane-library-skills-for-claude-code-cochrane-图书馆-claude-code-技能包)

# Cochrane Library Skills for Claude Code

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills that let Claude interact with the [Cochrane Library](https://www.cochranelibrary.com) through Chrome DevTools MCP.

Search Cochrane Reviews, browse review groups, extract metadata, export citations, download PDFs, and push to Zotero — all from the Claude Code CLI.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- Chrome browser (institutional or personal login for PDF download & export)
- [Zotero](https://www.zotero.org/) desktop app (optional, for citation export)
- Python 3 (optional, for Zotero push script)

## Skills

| Skill | Description | Invocation |
|-------|-------------|------------|
| `ch-search` | Keyword search with structured result extraction | `/ch-search asthma children` |
| `ch-advanced-search` | Filtered search: author, title, date, MeSH terms, review type | `/ch-advanced-search author: "Smith J" year: 2020-2025 asthma` |
| `ch-parse-results` | Re-parse an existing search results page | _(internal)_ |
| `ch-navigate-pages` | Pagination, sort order, results-per-page | `/ch-navigate-pages next` |
| `ch-paper-detail` | Extract full review metadata (abstract, authors, DOI, plain language summary) | `/ch-paper-detail CD012345` |
| `ch-download` | Download review PDFs to local disk | `/ch-download CD012345` |
| `ch-export` | Export citations as RIS/BibTeX/text, push to Zotero | `/ch-export CD012345 format: zotero` |

## Agent

**`cochrane-researcher`** — orchestrates all 7 skills. Handles access challenges, and supports multi-step workflows like "search → detail → export to Zotero → download PDF".

## Cochrane Library Concepts

### CD Numbers
Each Cochrane Review has a unique CD number (e.g., `CD012345`). The CD number is embedded in the DOI:
```
10.1002/14651858.CD012345.pub2
```
CD numbers serve as the primary identifier for all operations (detail, download, export).

### Database Types
| Abbreviation | Full Name |
|-------------|-----------|
| CDSR | Cochrane Database of Systematic Reviews |
| CENTRAL | Cochrane Central Register of Controlled Trials |
| CCA | Cochrane Clinical Answers |

### MeSH Terms
Cochrane Library supports MeSH (Medical Subject Headings) for precise searching in the advanced search skill.

## Installation

### 1. Install Chrome DevTools MCP server

```bash
claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
```

### 2. Install Cochrane Library skills

```bash
git clone https://github.com/cookjohn/cochrane-skills.git
cd cochrane-skills
cp -r skills/ agents/ .claude/
```

Or add to an existing project:

```bash
git clone https://github.com/cookjohn/cochrane-skills.git /tmp/cochrane-skills
cp -r /tmp/cochrane-skills/skills/ your-project/.claude/skills/
cp -r /tmp/cochrane-skills/agents/ your-project/.claude/agents/
```

### 3. Configure anti-detection (recommended)

Add to your `.claude.json` to prevent bot detection:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--ignoreDefaultChromeArg=--enable-automation",
        "--ignoreDefaultChromeArg=--disable-infobars",
        "--chromeArg=--disable-blink-features=AutomationControlled"
      ]
    }
  }
}
```

### 4. Launch Claude Code

```bash
claude
```

Skills and agent are picked up automatically. Try `/ch-search asthma` to verify.

## Project Structure

```
skills/
├── ch-search/SKILL.md              # Basic keyword search
├── ch-advanced-search/SKILL.md     # Filtered search (author, title, date, MeSH)
├── ch-parse-results/SKILL.md       # Parse existing results page (internal)
├── ch-navigate-pages/SKILL.md      # Pagination & sorting
├── ch-paper-detail/SKILL.md        # Review metadata extraction
├── ch-download/SKILL.md            # PDF download
└── ch-export/                      # Citation export & Zotero
    ├── SKILL.md
    └── scripts/
        └── push_to_zotero.py       # Zotero Connector API client
agents/
└── cochrane-researcher.md          # Agent: orchestrates all skills
```

## Key Features

### Evidence-Based Medicine Focus
Cochrane Reviews are gold-standard systematic reviews in healthcare. This skill set helps researchers:
- Search for clinical evidence across CDSR and CENTRAL
- Extract structured abstracts with plain language summaries
- Export citations in standard formats for systematic reviews
- Batch download evidence synthesis documents

### Cochrane-Specific Metadata
The skills handle Cochrane-specific fields:
- CD numbers as primary identifiers
- Plain language summaries (PLS)
- Review groups and editorial information
- Version/stage tracking (Protocol, Review, Update)
- MeSH term extraction

## Usage Examples

### Quick Literature Search
```
/ch-search "inhaled corticosteroids for asthma"
```

### Detailed Review Analysis
```
/ch-paper-detail CD012345
```

### Export to Zotero
```
/ch-export CD012345 format: zotero
```

### Combined Workflow
Just describe what you need in natural language:
> "Search for recent Cochrane Reviews on COVID-19 treatments, show me details of the top 3, and export them to Zotero."

The `cochrane-researcher` agent will orchestrate all steps.

## License

MIT

---

[English](#cochrane-library-skills-for-claude-code) | 简体中文

# Cochrane Library Skills for Claude Code (Cochrane 图书馆 Claude Code 技能包)

这是为 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 设计的技能包，通过 Chrome DevTools MCP 让 Claude 能够与 [Cochrane Library](https://www.cochranelibrary.com)（Cochrane 图书馆）进行交互。

您可以直接在 Claude Code 命令行中搜索 Cochrane 综述、浏览综述小组、提取元数据、导出引用、下载 PDF 以及推送到 Zotero。

## 前提条件

- 已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Chrome 浏览器（下载 PDF 和导出引用可能需要机构或个人登录）
- [Zotero](https://www.zotero.org/) 桌面版（可选，用于引用导出）
- Python 3（可选，用于 Zotero 推送脚本）

## 技能列表

| 技能名 | 描述 | 调用示例 |
|-------|-------------|------------|
| `ch-search` | 关键词搜索及结构化结果提取 | `/ch-search asthma children` |
| `ch-advanced-search` | 高级搜索：支持作者、标题、日期、MeSH 词、综述类型过滤 | `/ch-advanced-search author: "Smith J" year: 2020-2025 asthma` |
| `ch-parse-results` | 重新解析当前搜索结果页 | _(内部调用)_ |
| `ch-navigate-pages` | 翻页、排序及调整每页显示数量 | `/ch-navigate-pages next` |
| `ch-paper-detail` | 提取综述完整元数据（摘要、作者、DOI、简要语言总结） | `/ch-paper-detail CD012345` |
| `ch-download` | 下载综述 PDF 到本地磁盘 | `/ch-download CD012345` |
| `ch-export` | 导出引用为 RIS/BibTeX/文本格式，或推送到 Zotero | `/ch-export CD012345 format: zotero` |

## 智能体 (Agent)

**`cochrane-researcher`** — 协同调度上述 7 项技能。能够处理访问挑战，并支持多步骤工作流，例如：“搜索 → 查看详情 → 导出到 Zotero → 下载 PDF”。

## Cochrane 图书馆核心概念

### CD 编号 (CD Numbers)
每篇 Cochrane 综述都有一个唯一的 CD 编号（例如 `CD012345`）。该编号嵌入在 DOI 中：
```
10.1002/14651858.CD012345.pub2
```
CD 编号是所有操作（详情、下载、导出）的主要标识符。

### 数据库类型
| 缩写 | 全称 |
|-------------|-----------|
| CDSR | Cochrane Database of Systematic Reviews (系统评价数据库) |
| CENTRAL | Cochrane Central Register of Controlled Trials (对照试验注册库) |
| CCA | Cochrane Clinical Answers (临床答疑) |

### MeSH 词
Cochrane 图书馆支持 MeSH（医学主题词），可在高级搜索中进行精确检索。

## 安装指南

### 1. 安装 Chrome DevTools MCP 服务

```bash
claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
```

### 2. 安装 Cochrane Library 技能包

```bash
git clone https://github.com/cookjohn/cochrane-skills.git
cd cochrane-skills
cp -r skills/ agents/ .claude/
```

或者添加到现有项目中：

```bash
git clone https://github.com/cookjohn/cochrane-skills.git /tmp/cochrane-skills
cp -r /tmp/cochrane-skills/skills/ your-project/.claude/skills/
cp -r /tmp/cochrane-skills/agents/ your-project/.claude/agents/
```

### 3. 配置防检测（推荐）

在 `.claude.json` 中添加以下配置以防止机器人检测：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--ignoreDefaultChromeArg=--enable-automation",
        "--ignoreDefaultChromeArg=--disable-infobars",
        "--chromeArg=--disable-blink-features=AutomationControlled"
      ]
    }
  }
}
```

### 4. 启动 Claude Code

```bash
claude
```

技能和智能体将被自动识别。尝试运行 `/ch-search asthma` 进行验证。

## 项目结构

```
skills/
├── ch-search/SKILL.md              # 基础关键词搜索
├── ch-advanced-search/SKILL.md     # 高级过滤搜索（作者、标题、日期、MeSH）
├── ch-parse-results/SKILL.md       # 解析当前结果页（内部）
├── ch-navigate-pages/SKILL.md      # 分页与排序
├── ch-paper-detail/SKILL.md        # 综述元数据提取
├── ch-download/SKILL.md            # PDF 下载
└── ch-export/                      # 引用导出与 Zotero 推送
    ├── SKILL.md
    └── scripts/
        └── push_to_zotero.py       # Zotero Connector API 客户端
agents/
└── cochrane-researcher.md          # 智能体：调度所有技能
```

## 核心特性

### 循证医学关注
Cochrane 综述是医疗卫生领域的金标准系统评价。本技能包可帮助研究人员：
- 在 CDSR 和 CENTRAL 中搜索临床证据
- 提取带有简要语言总结（Plain Language Summaries）的结构化摘要
- 导出符合系统评价标准的引用格式
- 批量下载证据合成文档

### Cochrane 特定元数据
技能支持处理 Cochrane 特有的字段：
- 以 CD 编号作为主要标识符
- 简要语言总结 (PLS)
- 综述小组及编辑信息
- 版本/阶段追踪 (Protocol, Review, Update)
- MeSH 词提取

## 使用示例

### 快速文献搜索
```
/ch-search "inhaled corticosteroids for asthma"
```

### 详细综述分析
```
/ch-paper-detail CD012345
```

### 导出到 Zotero
```
/ch-export CD012345 format: zotero
```

### 组合工作流
只需用自然语言描述您的需求：
> "搜索关于 COVID-19 治疗的最新 Cochrane 综述，显示前 3 篇的详情，并将其导出到 Zotero。"

`cochrane-researcher` 智能体将自动完成所有步骤。

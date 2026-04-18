# 2026 AI Index Regional Notes

> 基于 Stanford HAI《2026 AI Index Report》整理的区域 AI 市场情报 wiki。为 AI 产品的全球市场进入决策提供数据参考。

## 这是什么

一份**按国家/地区组织**的 AI 市场情报库，来源于 Stanford HAI 刚发布的 [2026 AI Index Report](https://hai.stanford.edu/ai-index/2026-ai-index-report)（423 页，9 章）。

不是对报告的简单摘抄，而是**从市场进入和 GTM 视角重新组织**的结构化笔记：
- 每个国家 / 经济体有独立页面，覆盖技术发展、用户采用、教育与人才、政策监管、公众舆论、市场进入启示
- 跨区域主题（投资流动、AI 主权、教育全球化、人才迁移、公众信任）独立成页

## 从哪开始

**先读** [index.md](index.md) — 所有页面的目录和一句话描述

**按兴趣跳转：**
- 关心具体国家 → 点国家页（[united-states](united-states.md)、[china](china.md)、[singapore](singapore.md) 等 22 个）
- 关心跨区域主题 → 点概念页（[generative-ai-adoption](generative-ai-adoption.md)、[ai-sovereignty](ai-sovereignty.md)、[ai-investment-flows](ai-investment-flows.md) 等 7 个）
- 查看完整来源 → [sources/ai-index-report-2026.md](sources/ai-index-report-2026.md)
- 查看更新日志 → [log.md](log.md)

## 仓库结构

```
.
├── index.md                    # 目录总览
├── log.md                      # 按时间排序的变更日志
├── {country}.md                # 22 个国家/地区页
├── {concept}.md                # 7 个跨区域概念页
└── sources/
    └── ai-index-report-2026.md # 原始报告摘要
```

## 数据来源与局限

**单一来源**：所有数据点出自 Stanford HAI《2026 AI Index Report》第 9 版（2026 年 4 月发布）。报告本身整合了 Epoch AI、McKinsey、GitHub、LinkedIn、Ipsos、Pew Research Center 等多个数据源。

**已知局限**（报告本身明确标注）：
- OECD ICT 毕业生数据不包含印度、中国、大部分非洲
- K-12 AI 教育数据碎片化，常以 CS 教育数据代替
- 许多新兴市场存在系统性测量空白

因此本 wiki 的结论**属于数据截止 2026-04 的快照，不能替代本地市场调研**。特别是面向具体的市场进入决策时，建议结合当地一手资料交叉验证。

## 怎么做的（透明度说明）

- 整个 wiki 在 [Obsidian](https://obsidian.md) vault 里维护，使用 [Claude Code](https://claude.com/claude-code) 辅助整理
- 模式（pattern）参考自 Karpathy / "LLM Wiki" 思路：LLM 读源、提炼、填充跨页引用；人类提供方向和问题
- 每次 ingest 记录在 log.md 中
- Obsidian `[[wikilink]]` 语法在 GitHub 上不可点击，发布时已自动转换为标准 markdown 链接；引用到本 wiki 未发布页的地方显示为 *italic* 文本

## 引用 / 转载

如果你引用或转载这份 wiki 的分析，请标注来源：

- 原数据：Stanford HAI 2026 AI Index Report
- 重新组织：本仓库（`github.com/evie-jelabs/2026-ai-index-regional-notes`）

原报告的数据和观点归 Stanford HAI 所有；本仓库是对其数据的再组织和再分析。

---

## English summary

Regional AI market intelligence wiki based on Stanford HAI's 2026 AI Index Report (423 pages, 9 chapters). Reorganized country-by-country for go-to-market decision support. Covers 22 countries/regions and 7 cross-regional concepts (adoption, sovereignty, investment, talent, education, public trust, jagged frontier).

Start at [index.md](index.md). All pages in English.

**Data source**: [Stanford HAI AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report). Single-source snapshot with known measurement gaps in emerging markets — use with local primary research for actual market-entry decisions.

Built with [Obsidian](https://obsidian.md) + [Claude Code](https://claude.com/claude-code). Wikilinks converted to standard markdown links for GitHub rendering.

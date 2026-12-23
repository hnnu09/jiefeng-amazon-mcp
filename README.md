# JieFeng Amazon MCP Server (借风析品 Amazon MCP)

[![Website](https://img.shields.io/badge/Website-jiefengxp.com-10B981)](https://www.jiefengxp.com/)
[![MCP Console](https://img.shields.io/badge/MCP%20Console-Streamable%20HTTP-047857)](https://www.jiefengxp.com/mcp)
[![Marketplaces](https://img.shields.io/badge/Amazon%20Sites-14%20Marketplaces-blue)](https://www.jiefengxp.com/)
[![Tools](https://img.shields.io/badge/MCP%20Tools-68%20Tools-orange)](https://www.jiefengxp.com/mcp)

> **Official hosted Streamable HTTP MCP Server for Amazon sellers & e-commerce analysts — powered by [JieFengXP (借风析品)](https://www.jiefengxp.com/).**
>
> Connect **68 specialized Amazon market intelligence tools** and **14 official SOP Agent Skills** directly to **Claude, Cursor, Antigravity, OpenAI Codex CLI, Cherry Studio, Chatbox, ChatGPT Web, Coze**, and any MCP-compatible AI client.

---

## Key Highlights

- **14 Amazon Marketplaces**: US, UK (GB), DE, JP, CA, FR, IT, ES, MX, IN, BR, AU, AE, and SA — with localized currencies and search volume calibration.
- **68 Production Tools**: 66 Amazon market data tools + 2 free metadata/quota tools covering product research, reverse ASIN keyword lookup, 2-hour rank tracking, full-variant PPC ad analysis, competitor strategy timelines, zombie ASIN discovery, and 2026 FBA profit simulation.
- **14 Official SOP Skills**: Slash-command workflows (`/jf-asin-autopsy`, `/jf-blue-ocean-scout`, `/jf-ad-dayparting`, `/jf-keyword-matrix`, `/jf-profit-stress-test`, etc.) that orchestrate multi-tool analysis automatically.
- **Generous Free Tier**: Every registered user gets **30,000 free credits/month** (10,000/week cap; typical queries cost 1–5 credits; empty results & errors cost 0 credits; 40 req/min rate limit). No credit card required.
- **Zero Local Setup**: Hosted `Streamable HTTP` endpoint — no local database, scraper, or browser automation required.

---

## Tool Categories (68 Tools)

| Category | Capabilities |
| :--- | :--- |
| **Product & Category Research** | Leaf category market size trends, YoY growth, seasonality, CR5/CR10 concentration, price-segment supply/demand mismatch, breakout product radar, and 14-site global arbitrage scanning. |
| **Keyword & ABA Intelligence** | Keyword search volume & CPC overview, related keyword expansion, blue-ocean opportunity finder, ABA weekly trends, word frequency, and batch keyword lookup. |
| **ASIN Reverse Lookup & Competitor Compare** | Reverse ASIN organic & sponsored keywords, 100% traffic share attribution, 2–10 ASIN keyword gap matrix, variation breakdown, and 30-day/monthly order trends. |
| **PPC Advertising & 24H Dayparting** | Parent-ASIN ad campaign structure (SP/SB/SBV/HR), hourly ad timeline & sponsor rankings, 2-hour rank tracking, and competitor budget-depletion window detection. |
| **Competitor Strategy & Market Vane** | Automated detection of 7 operational actions (price changes, deals, coupons, title/image edits, new ad campaigns, variation splits/merges) with pre/post 7-day performance impact. |
| **Zombie ASIN Discovery & FBA Profit** | High-review out-of-stock / unavailable ASIN discovery, legacy keyword traffic verification, and 2026 FBA fee & net margin calculator. |

---

## Quick Start (3 Steps)

1. **Get Your Endpoint & API Key**
   Sign in for free at **[https://www.jiefengxp.com/mcp](https://www.jiefengxp.com/mcp)** (no credit card required) to obtain your pre-configured Streamable HTTP URL and personal key.
2. **Add to Your AI Client**
   Copy the one-click config for **Claude Desktop, Claude Code, Cursor, Antigravity, Cherry Studio, Codex CLI, Chatbox, ChatGPT Web, or Coze** directly from the console:
   ```json
   {
     "mcpServers": {
       "jiefeng-amazon-mcp": {
         "url": "https://www.jiefengxp.com/mcp/...",
         "headers": {
           "Authorization": "Bearer YOUR_API_KEY"
         }
       }
     }
   }
   ```
3. **Verify Connection (0 Credits)**
   Ask your AI assistant:
   > *"Check my JieFeng MCP `quota_status`."*

---

## 14 Official SOP Skills

| Command | Scenario | Description |
| :--- | :--- | :--- |
| `/jf-asin-autopsy` | Competitor Teardown | 360° ASIN analysis: variations, top keywords, strategy timeline & PPC campaigns |
| `/jf-blue-ocean-scout` | Product Research | Low-competition category vetting, low-review surging products & FBA margin check |
| `/jf-ad-dayparting` | PPC Optimization | 24H ad timeline & sponsor ranking to identify low-CPC off-peak bidding windows |
| `/jf-keyword-matrix` | Listing SEO | Multi-ASIN keyword gap matrix for title, bullets & 250-byte Search Terms |
| `/jf-aba-top3-monopoly` | Core Keywords | Extract ABA Top-3 clicked keywords and identify high-click/low-conversion gaps |
| `/jf-rank-drop-diagnosis` | Troubleshooting | Diagnose traffic/rank drops across market volatility, lost keywords & pricing |
| `/jf-zombie-revival` | Niche Recovery | Discover high-review out-of-stock ASINs with active legacy search demand |
| `/jf-global-arbitrage` | Global Expansion | Scan US bestsellers across 13 other Amazon marketplaces for white-space gaps |
| `/jf-profit-stress-test` | Margin Modeling | 2026 FBA fee & TACoS sensitivity matrix across peak/off-peak seasons |
| `/jf-brand-deep-dive` | Brand Analysis | Brand traffic quadrant, category share & cash-cow product line breakdown |
| `/jf-new-product-inventory` | Inventory Planning | Estimate initial FBA stock & capital based on comparable launch trajectories |
| `/jf-ppc-bid-planner` | PPC Architecture | Build a 30-day tiered campaign structure from category & surging keywords |
| `/jf-morning-watchlist` | Daily Briefing | Summarize rank movements & competitor alerts from your personal watchlist |
| `/jf-daily-anomaly-brief` | Market Radar | Track surging sales, price drops & operational events across categories |

---

## 中文简介

**借风析品 Amazon MCP 服务**（[https://www.jiefengxp.com/mcp](https://www.jiefengxp.com/mcp)）是基于 `Streamable HTTP` 协议的亚马逊市场数据 MCP 服务，覆盖 **14 大亚马逊站点**、开放 **68 个专业数据工具** 与 **14 套官方 SOP 技能包**：

- **全员免费额度**：登录 [借风析品官网](https://www.jiefengxp.com/) 即可免费使用，每月赠送 **30,000 积分**（常规调用 1~5 积分/次，空结果与报错 0 扣分）。
- **多端即插即用**：支持 Claude、Cursor、Antigravity、Cherry Studio、豆包桌面版、ChatGPT Web、扣子（Coze）等主流 AI 客户端。
- **更多功能**：除 MCP 服务外，官网同时提供网页云端工作台与 Chrome / Edge 随行浏览器插件（详见 [借风析品帮助中心](https://www.jiefengxp.com/help)）。

---

## Disclaimer

Estimated metrics are modeled from public marketplace signals for product research and operational reference only. JieFengXP (借风析品) is an independent third-party platform and is not affiliated with or endorsed by Amazon.com, Inc.

<div align="center">

# JieFeng Amazon MCP Server (借风析品 Amazon MCP)

**Turn Claude, Cursor, Antigravity, Cherry Studio, or any AI client into a 24/7 Amazon Product Research, Keyword & PPC Analyst.**

[![MCP Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e?style=flat-square)](https://www.jiefengxp.com/mcp)
[![Tools](https://img.shields.io/badge/Tools-68%20Production%20APIs-10b981?style=flat-square)](#-68-production-tools-across-6-categories)
[![Skills](https://img.shields.io/badge/SOP%20Skills-14%20Slash%20Workflows-2563eb?style=flat-square)](#-14-official-sop-agent-skills)
[![Marketplaces](https://img.shields.io/badge/Amazon%20Sites-14%20Marketplaces-f59e0b?style=flat-square)](#-key-highlights)
[![Free Tier](https://img.shields.io/badge/Free%20to%20Use-30%2C000%20Credits%2FMonth-16a34a?style=flat-square)](#-free-quota--zero-friction-access)

**English** | **[简体中文](./README.zh-CN.md)** | **[Get Free Endpoint](https://www.jiefengxp.com/mcp)** | **[Web Workbench](https://www.jiefengxp.com)** | **[Help Center](https://www.jiefengxp.com/help)**

<br />

<img src="./assets/mcp_overview.png" alt="JieFeng Amazon MCP Server Overview" width="820" />

</div>

---

## Why JieFeng Amazon MCP?

Amazon sellers and e-commerce analysts spend hours every week exporting CSVs across multiple tabs — category size, reverse ASIN keywords, ad campaigns, 2-hour rank checks, variation breakdowns, and FBA margin sheets — before making a single decision.

**JieFeng Amazon MCP** exposes **68 production Amazon market intelligence tools** and **14 official SOP Agent Skills** via a hosted **Streamable HTTP** MCP endpoint. Connect it in under 60 seconds and let your AI assistant run full multi-step teardowns directly in chat.

```mermaid
flowchart LR
    A["AI Client<br/>Claude / Cursor / Antigravity / Cherry Studio / Coze"] -->|"1 Prompt or /jf-* Skill"| B["JieFeng Amazon MCP<br/>Hosted Streamable HTTP"]
    B --> C["68 Market Data Tools<br/>14 Amazon Marketplaces"]
    C --> D["Category & Blue Ocean"]
    C --> E["Reverse ASIN & ABA"]
    C --> F["30-Day Strategy Timeline"]
    C --> G["24H PPC Dayparting"]
    C --> H["2026 FBA Profit Matrix"]
    D & E & F & G & H --> I["Structured Teardown Report<br/>& Actionable Bid/Margin Plan"]
```

---

## Key Highlights

- **14 Amazon Marketplaces**: `US`, `UK (GB)`, `DE`, `JP`, `CA`, `FR`, `IT`, `ES`, `MX`, `IN`, `BR`, `AU`, `AE`, and `SA` — all unlocked out of the box with localized currencies and calibrated search volumes.
- **68 Production Tools**: 66 specialized Amazon intelligence APIs + 2 free metadata/quota tools covering category research, reverse ASIN lookup, 2-hour rank tracking, full-variant PPC dissection, 30-day competitor strategy timelines, zombie ASIN discovery, and 2026 FBA profit calculation.
- **14 Official SOP Agent Skills**: Ready-to-use slash workflows (`/jf-asin-autopsy`, `/jf-blue-ocean-scout`, `/jf-ad-dayparting`, `/jf-keyword-matrix`, `/jf-profit-stress-test`, etc.) that chain multiple MCP tools like a senior Amazon operator.
- **Free to Use — No Credit Card Required**: Sign in at [jiefengxp.com/mcp](https://www.jiefengxp.com/mcp) to use the **Web Workbench, Chrome/Edge Extension, and Amazon MCP** for free. Every registered user receives **30,000 free credits/month** (`10,000/week` cap; normal calls cost `1–5` credits; `NO_DATA` and errors cost `0` credits; `40 req/min` rate limit).
- **Zero Local Infrastructure**: Hosted remote Streamable HTTP MCP — no headless browser, proxies, local database, or scraping scripts to maintain.

---

## Real-World Demo: 3-Minute AI Teardown of a \$307k/Month Seasonal Launch

With a single prompt chaining JieFeng MCP tools, AI analyzed a surging US seasonal launch (`cordless snow shovel`, 109 days live, 86 reviews, \$149.99, ~2,050 units / \$307,480/month) and uncovered what static tools miss:

- **Not an organic launch**: Caught 14 operational actions in 30 days — 80 days parked at \$259.99 to anchor strikethrough pricing, a -38.5% price cut + variation merge (`2 → 46` reviews), followed by two review wipes (`-10` and `-18`) and an emergency parent-ASIN switch.
- **24H PPC dayparting & 41.3% ad waste**: Detected 100% SP reliance (`SB=0`, `SBV=0`), peak PST `08:00–10:00` bidding vs. `00:00–04:00` shutoff, and 41.3% of top-30 ad traffic leaking into irrelevant terms (`electric throw` blankets, car mini blowers, branded `snow joe`).
- **2026 FBA break-even & clearance cliff**: Modeled exact 2026 FBA fee (`$17.48`) + 15% referral (`$22.50`) → **break-even TACoS is only `27.27%`**, and liquidating 1,000 leftover units at `$99.99` in February loses `-$13.60/unit`.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/demo_2h_ad_heatmap.png" alt="24H 2-Hour Ad Dayparting Heatmap" />
      <p align="center"><em>24H (2-Hour Slot) PPC Dayparting Heatmap & Campaign Ranking</em></p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/demo_profit_stress_test.png" alt="2026 FBA Profit Stress Test" />
      <p align="center"><em>Automated 2026 FBA Fee & Multi-TACoS Profit Stress Test</em></p>
    </td>
  </tr>
</table>

<details>
<summary><b>Click to view the 30-Day Competitor Operational Strategy Timeline (14 Detected Actions)</b></summary>
<br />
<img src="./assets/demo_strategy_timeline.png" alt="30-Day Competitor Operational Strategy Timeline" width="760" />
</details>

---

## Quick Start (60 Seconds)

### Step 1: Get Your Free Endpoint & Key
Sign in for free at **[https://www.jiefengxp.com/mcp](https://www.jiefengxp.com/mcp)** (no purchase or credit card required). Your pre-configured Streamable HTTP endpoint and personal key are generated automatically.

### Step 2: Connect Your AI Client

<details open>
<summary><b>Claude Desktop / Cursor / Antigravity / Cherry Studio / Chatbox (Standard JSON)</b></summary>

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
> Copy the exact URL with your personal key directly from the **[MCP Console](https://www.jiefengxp.com/mcp)** (supports 1-click copy for 11+ clients including Claude Code, OpenAI Codex CLI, Doubao Desktop, ChatGPT Web, Coze, and OpenClaw).

</details>

<details>
<summary><b>Claude Code (CLI One-Liner)</b></summary>

```bash
claude mcp add --transport http jiefeng-amazon-mcp "https://www.jiefengxp.com/mcp/..." \
  --header "Authorization: Bearer YOUR_API_KEY"
```

</details>

### Step 3: Verify Connection (0 Credits)
Send this prompt to your AI assistant:

```text
Check my JieFeng MCP quota_status.
```

---

## Copy-Paste Prompts to Try Right Now

| Goal | Copy-Paste Prompt |
| :--- | :--- |
| **360° Competitor Teardown** | `Run a full teardown of US ASIN B07N7KFHVH: parent vs. child monthly sales split, top 20 traffic keywords, 30-day operational strategy events (price/title/image/variation changes), and parent PPC campaign structure.` |
| **24H Off-Peak PPC Bidding** | `Analyze the 24-hour ad timeline and top ad sponsors for US keyword "cordless snow shovel". Find the exact PST hours where top competitors run out of budget and build an off-peak dayparting bid table.` |
| **Multi-ASIN Keyword Gap + 250B ST** | `Compare my US ASIN B07N7KFHVH against B08N5WRWNW and B09V3KXJPB. Output shared core keywords, high-volume gap keywords I'm missing, irrelevant negative candidates, and a deduplicated 250-byte UTF-8 Search Terms string.` |
| **2026 FBA Margin Stress Test** | `Calculate 2026 FBA fees and net profit for US ASIN B0HHWRXXL9 at $149.99 (landed cost $60, 6% return rate) across 18% / 25% / 35% TACoS, and model the break-even TACoS and $99.99 clearance loss.` |
| **14-Site Global Arbitrage** | `Scan US bestseller B07N7KFHVH across all 13 other Amazon marketplaces (UK, DE, JP, CA, FR, IT, ES, AU, etc.) to identify white-space markets, local price gaps, and cross-border expansion opportunities.` |

---

## 68 Production Tools Across 6 Categories

| Category | Core Capabilities |
| :--- | :--- |
| **Product & Category Research** | Leaf category market size trends, YoY growth, 24-month seasonality, CR5/CR10 concentration, price-segment supply/demand mismatch, breakout product radar, and 14-site global arbitrage scanning. |
| **Keyword & ABA Intelligence** | Keyword weekly search volume & CPC overview, related keyword expansion, blue-ocean opportunity finder, ABA weekly trends, word frequency mining, and batch keyword lookup. |
| **Reverse ASIN & Competitor Matrix** | Reverse ASIN organic & sponsored keywords, 100% traffic attribution, 2–10 ASIN keyword gap comparison, variation sales/traffic split, and 30-day / monthly order trends. |
| **PPC Advertising & 24H Dayparting** | Parent-ASIN ad campaign & ad-group structure (`SP` / `SB` / `SBV` / `HR`), 24H hourly ad timeline & sponsor ranking, 2-hour rank tracking, and competitor budget-depletion window detection. |
| **Competitor Strategy & Market Vane** | Automated tracking of 7 operational actions (price cuts, deals, coupons, title/image diffs, new campaigns, variation merges/splits) with pre/post 7-day traffic & BSR impact, plus market volatility index. |
| **Zombie ASIN & 2026 FBA Profit** | High-review out-of-stock / unavailable ASIN discovery, legacy keyword demand verification, and localized 2026 FBA fee & net margin modeling. |

---

## 14 Official SOP Agent Skills

Download the official Skills bundle from the **[MCP Console](https://www.jiefengxp.com/mcp)** and trigger multi-tool workflows with a single `/` command:

| Slash Command | Scenario | What It Automates |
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

## Free Quota & Zero-Friction Access

| Policy Item | Details |
| :--- | :--- |
| **Cost** | **Free to use upon sign-in** (Web Workbench + Chrome/Edge Extension + Amazon MCP) |
| **Monthly MCP Credits** | **30,000 free credits / month** (resets on the 1st of every month at 00:00) |
| **Weekly Cap** | **10,000 credits / week** (resets every Monday at 00:00) |
| **Credit Cost** | Typical calls: **1–5 credits**; `quota_status` & `marketplace_meta`: **0 credits** |
| **Failure Protection** | `NO_DATA` responses and API errors always cost **0 credits** |
| **Rate Limit & Isolation** | **40 req / min**, dedicated long-lived API key (never conflicts with web or browser extension sessions) |

---

## Related Ecosystem

- **Web Workbench**: [https://www.jiefengxp.com](https://www.jiefengxp.com) — Full visual dashboard for product research, keyword mining, 30-day strategy timelines & 2H ad heatmaps.
- **Browser Extension (Chrome / Edge)**: Search-page ASIN cards, overview bar, 7-in-1 product drawer, 1688 image sourcing & batch live rank checker (up to 200 keywords with real ZIP codes).
- **Help Center & Docs**: [https://www.jiefengxp.com/help](https://www.jiefengxp.com/help)

---

## Disclaimer

Estimated sales, traffic shares, and modeled metrics are calculated by JieFengXP from publicly available marketplace signals for research and operational reference only. JieFengXP (借风析品) is an independent third-party platform and is not affiliated with, sponsored by, or endorsed by Amazon.com, Inc.

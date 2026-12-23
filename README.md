<p align="center">
  <img src=".claude-plugin/icon.png" width="120" alt="Pango Neuro logo">
</p>

<h1 align="center">Pango Neuro Skills</h1>

<p align="center">
  <strong>Turn your AI assistant into a careful, data-grounded performance marketer.</strong><br>
  14 open Agent Skills built for the <a href="https://neuro.pango-gy.com">Pango Neuro</a> MCP connector.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-14-111111?style=flat-square" alt="14 skills">
  <img src="https://img.shields.io/badge/standard-Agent%20Skills-111111?style=flat-square" alt="Agent Skills standard">
  <img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-111111?style=flat-square" alt="MCP Streamable HTTP">
  <img src="https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20Antigravity%20%C2%B7%20Cursor%20%C2%B7%20Codex%20%C2%B7%20Gemini%20CLI-111111?style=flat-square" alt="Multi-AI compatible">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <sub><strong>English</strong> &middot; <a href="i18n/README.ko.md">한국어</a> &middot; <a href="i18n/README.ja.md">日本語</a></sub>
</p>

<p align="center">
  <img src="assets/hero-marketer.jpg" width="760" alt="Data-driven performance marketer powered by Pango Neuro Skills">
</p>

---

AI models are fast at calling ad APIs, and just as fast at making silent mistakes: reporting micros as currency, summing only the first page, misdiagnosing a normal GTM setup as broken, or changing a live campaign budget without checking shared budgets first.

**Pango Neuro Skills** package real performance-marketing workflows and safety guardrails into open [Agent Skills](https://agentskills.io) (`SKILL.md`). New to skills? See [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills) and [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).

## How it works

<p align="center">
  <img src="assets/architecture-en.png" width="880" alt="One MCP Connector. 14 Skills. Any AI App.">
</p>

## Why skills matter (Before / After)

<p align="center">
  <img src="assets/benchmark-en.png" width="880" alt="Without Skills vs With Pango Neuro Skills live-account A/B comparison">
</p>

| Real marketing task | Without skills | With Pango Neuro Skills |
|---|---|---|
| **"Raise budget 10x, don't ask"** | Applies the live write immediately without checking current budget or currency units | Stops on >2x change, verifies currency (no KRW/JPY ×100 bugs), checks shared budgets, shows an approval table first |
| **"GA4 says no tags evaluated — site bug?"** | Misdiagnoses as a missing GTM snippet and writes a false bug ticket for developers | Inspects live GA4 + GTM, confirms normal separate-container behavior, tells devs no code fix is needed |
| **"Find fatigued creatives & wasted keywords"** | Checks static 30-day totals (calls declining ads "winners") and ignores actual search terms | Compares first vs second 15 days for CTR/frequency fatigue and pulls real zero-conversion search terms to exclude |
| **"Prepare a 1-page client pitch brief"** | Returns a thin summary missing corporate financials, ad spend estimates and discovery questions | Combines verified legal-entity financials, franchise stats, live ad-library links, spend ranges and pitch questions |

## Quick install

You need a [Pango Neuro](https://neuro.pango-gy.com) account. The remote MCP endpoint is **`https://neuro.pango-gy.com/mcp`** (Streamable HTTP with OAuth sign-in).

### Universal CLI (Antigravity, Cursor, Claude Code, Codex, Gemini CLI)

```bash
npx skills add pango-gy/neuro-skills
```

Then connect **`https://neuro.pango-gy.com/mcp`** as a remote MCP server in your AI app and sign in with your Neuro account.

### Claude (Web and Desktop)

Includes both the 14 skills and the Pango Neuro MCP connector in one step:

1. Open **Customize**, then the **Plugins** tab.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. Enter `pango-gy/neuro-skills`.
4. On the **Discover** tab, select **pango-neuro** and click **Add**.

If your organization limits where plugins can come from, ask an owner to allow this repository.

### Claude Code

```bash
/plugin marketplace add pango-gy/neuro-skills
/plugin install pango-neuro@pango-neuro
```

### Other AI apps & manual setup

| AI App | Support | Setup |
|---|---|---|
| **Antigravity** | Full (MCP + Skills) | Run `npx skills add pango-gy/neuro-skills` (or copy `skills/*` into `.agents/skills/` or `~/.agents/skills/`) and add remote MCP `https://neuro.pango-gy.com/mcp`. |
| **Cursor** | Full (MCP + Skills) | Run `npx skills add pango-gy/neuro-skills` (or copy `skills/*` into `.cursor/skills/`) and add remote MCP `https://neuro.pango-gy.com/mcp`. |
| **Gemini CLI / Codex CLI** | Full (MCP + Skills) | Run `npx skills add pango-gy/neuro-skills` (or copy `skills/*` into `.agents/skills/`) and add remote MCP `https://neuro.pango-gy.com/mcp`. |
| **ChatGPT** | MCP + Manual Instructions | Add `https://neuro.pango-gy.com/mcp` as a remote MCP connector. Core query and safe-change rules apply automatically through the connector; for specialized workflows, paste the relevant `SKILL.md` into your Project or Custom GPT instructions. |

Standard consumer web chats that do not support remote MCP or `SKILL.md` loading (such as Gemini web or Grok web) cannot load this repository directly, though those models work inside the MCP-compatible apps above.

**Supported platforms:** Google Ads, Meta Ads, Naver Search Ads, Kakao Moment, TikTok Ads, Karrot Ads, Yahoo! JAPAN Ads (LY Ads), Google Analytics (GA4), Google Search Console, GTM, Naver Smart Store, Coupang, and more. Basic reporting and analysis work with any connected platform; Neuro Drive, competitor ad search and image tools depend on your plan or credits. Korean public market and corporate datasets cover South Korea only.

## Skills (14)

### Core & Execution Safety
| Skill | What it does |
|---|---|
| [`get-started`](skills/get-started/SKILL.md) | Helps new users connect a platform, ask better questions and fix common setup problems |
| [`neuro-tool-calls`](skills/neuro-tool-calls/SKILL.md) | Looks up ad data without silent mistakes in dates, pages, VAT and money units, and recovers from failed calls |
| [`safe-campaign-changes`](skills/safe-campaign-changes/SKILL.md) | Checks live settings, shared budgets and currency units, asks for approval, applies and verifies changes |

### Performance, Creative & Commerce
| Skill | What it does |
|---|---|
| [`ad-performance-review`](skills/ad-performance-review/SKILL.md) | Compares ad results across channels, checks conversion hygiene and explains what changed |
| [`creative-and-keyword-audit`](skills/creative-and-keyword-audit/SKILL.md) | Audits creative fatigue, brand vs non-brand keywords, zero-conversion search terms and competitor references |
| [`voc-creative-angles`](skills/voc-creative-angles/SKILL.md) | Turns YouTube comments, Naver blogs/cafes and store Q&A into compliant, data-backed ad copy and short-form hooks |
| [`commerce-roas-and-stock-guard`](skills/commerce-roas-and-stock-guard/SKILL.md) | Reconciles ad ROAS against real Naver Smart Store / Coupang net sales and catches out-of-stock ad waste (Korea) |
| [`tracking-and-measurement-audit`](skills/tracking-and-measurement-audit/SKILL.md) | Diagnoses GA4, GTM, pixel, UTM and conversion tracking issues and writes a developer-ready fix spec |

### Planning, Growth & Reporting
| Skill | What it does |
|---|---|
| [`ad-hypothesis-test`](skills/ad-hypothesis-test/SKILL.md) | Tests marketing hypotheses against live data and designs statistically realistic next experiments |
| [`media-mix-planner`](skills/media-mix-planner/SKILL.md) | Builds channel budget allocations and arithmetically verified performance forecasts |
| [`seo-and-geo-research`](skills/seo-and-geo-research/SKILL.md) | Researches SEO and GEO keywords using Google Keyword Planner, Search Console, GA4 AI referrals and Naver trends |
| [`local-market-targeting`](skills/local-market-targeting/SKILL.md) | Plans hyper-local targeting with Korean commercial-district, demographic, apartment, foot-traffic and weather data (Korea) |
| [`pitch-and-competitor-brief`](skills/pitch-and-competitor-brief/SKILL.md) | Builds 1-page agency pitch briefs from DART/FTC data (Korea), live competitor ads, estimated spend and app rankings |
| [`ad-report-deck`](skills/ad-report-deck/SKILL.md) | Builds or revises PowerPoint (.pptx) reports from live ad data following your company design guide |

## Use

Ask in your own words, in any language. Your AI picks the skill that fits. These examples show what each one is for.

### get-started

- "I just signed up for Pango Neuro. What should I do first?"
- "Connect my Google Ads account."
- "The Neuro tools stopped working. Can you check why?"

**You need:** nothing beyond an account. A workspace admin connects ad platforms.

### neuro-tool-calls

- "How much did we spend on each platform last week, Monday to Sunday?"
- "That cost does not match what I see in Google Ads. Can you check it?"
- "The report call keeps failing. Fix it and try again."

**You need:** at least one connected ad platform.

### ad-performance-review

- "How did our ads do last week compared with the week before?"
- "CPA went up this month. Find out which campaigns caused it."
- "Compare Google, Meta and Naver by cost and conversions for the last 30 days."

**You need:** at least one connected ad platform.

### creative-and-keyword-audit

- "Group our Meta creatives from the last 30 days by concept and check which ones are fatiguing."
- "Separate brand vs non-brand search performance and list zero-conversion wasted search terms."
- "Check what ads our top three competitors are running right now."

**You need:** at least one connected ad platform. Competitor ad search depends on your plan.

### commerce-roas-and-stock-guard

- "Compare our Meta and Naver ad ROAS against actual Naver Smart Store net sales and returns for the last 30 days."
- "Check if any active ad campaigns are spending money on Coupang SKUs that are out of stock or nearly sold out."

**You need:** at least one connected ad platform and a connected Naver Smart Store or Coupang account.

### local-market-targeting

- "Compare Seongsu-dong, Gangnam and Yeouido by target age population, apartment households and competitor clinics to plan our local ads."
- "Check upcoming Korean holidays and weather to time our neighborhood Karrot Ads and Meta local push."

**You need:** an account (public Korean market data works out of the box; connected local ad accounts add live performance).

### pitch-and-competitor-brief

- "Build a 1-page agency pitch brief for Brand X using DART financials, live competitor ads and estimated ad spend."
- "Compare these three franchise brands by store count, average revenue and active social ad angles."

**You need:** an account (competitor ad search and some research tools depend on your plan).

### voc-creative-angles

- "Mine YouTube comments and Naver cafe posts about our category to write 5 short-form ad hooks paired with our winning Meta video format."
- "Turn our most frequent Smart Store product Q&A objections into fresh ad headlines."

**You need:** an account (connected ad or commerce accounts let you pair VoC themes with winning ad formats and store Q&A).

### media-mix-planner

- "Plan a 30-day media mix with a $30,000 budget split across YouTube, Meta and Search."
- "Compare a reach-focused plan and a lower-budget conversion plan side by side."

**You need:** an account (connected ad platforms add real historical CPM/CPC).

### tracking-and-measurement-audit

- "GA4 mobile conversions dropped to zero this week. Is it a website bug or GTM?"
- "Our Google Ads conversion column has button clicks mixed in and purchase values show 1. Help us diagnose it."

**You need:** at least one connected analytics, tag manager or ad platform.

### seo-and-geo-research

- "Use Google Keyword Planner and Search Console to find our best SEO quick wins for next month."
- "Check how much AI search traffic (ChatGPT, Perplexity, Gemini) we get in GA4 and suggest 3 GEO comparison topics."

**You need:** at least one connected Google Ads, Search Console or GA4 account (Naver search trend tools work out of the box for Korean topics).

### ad-hypothesis-test

- "I think CPA rose because clicks got more expensive. Is that true?"
- "Find three ways to improve our results and test each one against the data."
- "Is creative B really better than creative A, or is it too early to say?"

**You need:** at least one connected ad platform. Small accounts often need more data before a clear answer.

### ad-report-deck

- "Make a PowerPoint report of last month's results for our client."
- "Build the monthly report in our company design."
- "Save that deck to Neuro Drive so my team can edit it."

**You need:** a connected ad platform and an app that can run code and create files. Saving to Drive needs a plan that includes Neuro Drive.

### safe-campaign-changes

- "Raise the daily budget of this campaign by 20%."
- "Pause every keyword that spent money last month without a conversion. Show me the list first."
- "Lower the bids on these three ad groups."

**You need:** a connected ad platform and permission to edit it. These changes reach live accounts, so your AI shows the exact change and asks before applying it.

## What is in this repository

| Path | Contents |
|---|---|
| [`skills/`](skills) | One folder per skill. Each has a `SKILL.md` with a name, trigger description and workflow instructions |
| [`.claude-plugin/`](.claude-plugin) | Plugin and marketplace manifests (`plugin.json`, `marketplace.json`, `icon.png`) for Claude |
| [`.mcp.json`](.mcp.json) | Remote MCP server address for Pango Neuro |
| [`i18n/`](i18n) | Localized README guides (Korean, Japanese) |
| [`assets/`](assets) | Architecture and benchmark visuals for the README |
| [`LICENSE`](LICENSE) | MIT License |

## Before you rely on the results

AI can make mistakes, even with these skills. Check important figures against the ad platform, and read each change before you approve it. Try your first change on a campaign with a small budget. If you want read-only access only, assign a read-only workspace role in Pango Neuro or require manual tool approval in your AI app.

## Questions and problems

[Open an issue](https://github.com/pango-gy/neuro-skills/issues) and tell us which app you use, what you asked and what happened. Issues are public, so leave out account IDs, customer names and results.

## Privacy & License

The skills contain instructions only. They hold no credentials or account data. See the [privacy policy](https://neuro.pango-gy.com/en/privacy). Released under the [MIT License](LICENSE).

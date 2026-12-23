# Pango Neuro skills

Skills that help AI assistants (Claude, Antigravity, Cursor, Gemini CLI, Codex, ChatGPT and other MCP-compatible apps) work with the [Pango Neuro](https://neuro.pango-gy.com) connector. A skill is a short set of instructions your AI reads when your request matches it, so you do not have to explain each step yourself.

New to skills? See [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills) and [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude). The format follows the open [Agent Skills](https://agentskills.io) standard (`skills/<name>/SKILL.md`), so any app that reads `SKILL.md` and connects to remote MCP servers can use these files.

## Skills

| Skill | What it does |
|---|---|
| [`get-started`](skills/get-started/SKILL.md) | Helps new users connect a platform, ask better questions and fix common problems |
| [`neuro-tool-calls`](skills/neuro-tool-calls/SKILL.md) | Looks up ad data without the usual mistakes in dates, pages and money units, and fixes failed calls |
| [`ad-performance-review`](skills/ad-performance-review/SKILL.md) | Compares ad results across channels and explains what changed |
| [`creative-and-keyword-audit`](skills/creative-and-keyword-audit/SKILL.md) | Audits creative fatigue, brand vs non-brand keywords, wasted search terms and competitor ads |
| [`commerce-roas-and-stock-guard`](skills/commerce-roas-and-stock-guard/SKILL.md) | Reconciles ad ROAS against real Naver Smart Store / Coupang net sales and catches out-of-stock ad waste (Korea) |
| [`local-market-targeting`](skills/local-market-targeting/SKILL.md) | Plans hyper-local targeting with Korean commercial-district, demographic, apartment, foot-traffic and weather data (Korea) |
| [`pitch-and-competitor-brief`](skills/pitch-and-competitor-brief/SKILL.md) | Builds agency pitch briefs from DART/FTC data (Korea), live competitor ads, estimated spend and app rankings |
| [`voc-creative-angles`](skills/voc-creative-angles/SKILL.md) | Turns YouTube comments, Naver blogs/cafes and store Q&A into compliant, data-backed ad copy and short-form hooks |
| [`media-mix-planner`](skills/media-mix-planner/SKILL.md) | Builds channel budget allocations and sanity-checked performance forecasts |
| [`tracking-and-measurement-audit`](skills/tracking-and-measurement-audit/SKILL.md) | Diagnoses GA4, GTM, pixel, UTM and conversion tracking issues and writes a fix spec |
| [`seo-and-geo-research`](skills/seo-and-geo-research/SKILL.md) | Researches SEO and GEO keywords using Google Keyword Planner, Search Console, GA4 AI referrals and Naver trends |
| [`ad-hypothesis-test`](skills/ad-hypothesis-test/SKILL.md) | Tests your ideas against ad data and plans the next experiment |
| [`ad-report-deck`](skills/ad-report-deck/SKILL.md) | Turns ad data into a PowerPoint report that follows your design guide |
| [`safe-campaign-changes`](skills/safe-campaign-changes/SKILL.md) | Checks, confirms, applies and verifies changes to live campaigns |

## Install

You need a Pango Neuro account. The plugin includes the skills and the remote MCP connector `https://neuro.pango-gy.com/mcp` (Streamable HTTP with OAuth sign-in). Sign in with your Neuro account when asked.

**Supported platforms:** Google Ads, Meta Ads, Naver Search Ads, Kakao Moment, TikTok Ads, Karrot Ads, Yahoo! JAPAN Ads (LY Ads), Google Analytics (GA4), Google Search Console, GTM, Naver Smart Store, Coupang, and more. Basic reporting and analysis work with any connected platform; Neuro Drive, competitor ad search and image tools depend on your plan or credits. Korean public market and corporate datasets cover South Korea only.

### Claude (web and desktop)

1. Open **Customize**, then the **Plugins** tab.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. Enter `pango-gy/neuro-skills`.
4. On the **Discover** tab, select **pango-neuro** and click **Add**.

If your organization limits where plugins can come from, ask an owner to allow this repository.

### Claude Code

```
/plugin marketplace add pango-gy/neuro-skills
/plugin install pango-neuro@pango-neuro
```

### Other AI apps (Antigravity, Cursor, Gemini CLI, Codex, ChatGPT)

All non-Claude apps connect to the same remote MCP server **`https://neuro.pango-gy.com/mcp`** (Streamable HTTP with OAuth sign-in).

| AI App | Support | Setup |
|---|---|---|
| **Antigravity** | Full (MCP + Skills) | Add remote MCP `https://neuro.pango-gy.com/mcp` and copy `skills/*` into `.agents/skills/` (project) or `~/.agents/skills/` (global). |
| **Cursor** | Full (MCP + Skills) | Add remote MCP `https://neuro.pango-gy.com/mcp` in MCP settings and copy `skills/*` into `.cursor/skills/` or `.agents/skills/`. |
| **Gemini CLI / Codex CLI** | Full (MCP + Skills) | Add remote MCP `https://neuro.pango-gy.com/mcp` and copy `skills/*` into `.agents/skills/` (or the app's configured skills folder). |
| **ChatGPT** | MCP + Manual Instructions | Add `https://neuro.pango-gy.com/mcp` as a remote MCP connector. Core query and safe-change rules apply automatically through the connector; for specialized workflows, paste the relevant `SKILL.md` into your Project or Custom GPT instructions. |

Standard consumer web chats that do not support remote MCP or `SKILL.md` loading (such as Gemini web or Grok web) cannot load this repository directly, though those models work inside MCP-compatible apps above.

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

**You need:** a connected ad platform and permission to edit it. These changes reach live accounts, so Claude shows the exact change and asks before applying it.

## What is in this repository

| Path | Contents |
|---|---|
| [`skills/`](skills) | One folder per skill. Each has a `SKILL.md` with a name, a description that tells Claude when to use it, and the instructions |
| [`.claude-plugin/`](.claude-plugin) | The plugin and marketplace files that Claude installs from |
| [`.mcp.json`](.mcp.json) | The address of the Pango Neuro connector |

## Before you rely on the results

AI can make mistakes, even with these skills. Check important figures against the ad platform, and read each change before you approve it. Try your first change on a campaign with a small budget. If you want read-only access only, assign a read-only workspace role in Pango Neuro or require manual tool approval in your AI app.

## Questions and problems

[Open an issue](https://github.com/pango-gy/neuro-skills/issues) and tell us which app you use, what you asked and what happened. Issues are public, so leave out account IDs, customer names and results.

## Privacy

The skills contain instructions only. They hold no credentials or account data. See the [privacy policy](https://neuro.pango-gy.com/en/privacy).

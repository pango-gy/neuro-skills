# Pango Neuro skills

Skills that help Claude work with the [Pango Neuro](https://neuro.pango-gy.com) connector. A skill is a short set of instructions Claude reads when your request matches it, so you do not have to explain each step yourself.

| Skill | What it does |
|---|---|
| [`get-started`](skills/get-started/SKILL.md) | Helps new users connect a platform, ask better questions and fix common problems |
| [`neuro-tool-calls`](skills/neuro-tool-calls/SKILL.md) | Looks up ad data without the usual mistakes in dates, pages and money units, and fixes failed calls |
| [`ad-performance-review`](skills/ad-performance-review/SKILL.md) | Compares ad results across channels and explains what changed |
| [`ad-hypothesis-test`](skills/ad-hypothesis-test/SKILL.md) | Tests your ideas against ad data and plans the next experiment |
| [`ad-report-deck`](skills/ad-report-deck/SKILL.md) | Turns ad data into a PowerPoint report that follows your design guide |
| [`safe-campaign-changes`](skills/safe-campaign-changes/SKILL.md) | Checks, confirms, applies and verifies changes to live campaigns |

## Install

You need a Pango Neuro account. The plugin includes the skills and the connector `https://neuro.pango-gy.com/mcp`. Sign in with your Neuro account when asked.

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

### Other apps that support skills

1. Add `https://neuro.pango-gy.com/mcp` as a remote MCP server and sign in.
2. Copy the folders inside `skills/` to the place your app reads skills from. Its documentation says where.

## Use

Ask in your own words, in any language. Claude picks the skill that fits. These examples show what each one is for.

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

## Privacy

The skills contain instructions only. They hold no credentials or account data. See the [privacy policy](https://neuro.pango-gy.com/en/privacy).

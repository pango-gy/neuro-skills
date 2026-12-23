---
name: neuro-tool-calls
description: Look up ad data with Pango Neuro tools without mistakes, covering tool search, argument and field names, dates, pages, money units and errors. Use for a direct data question such as a cost, a list or a table for a period, when a specific data query fails, times out or comes back empty, or when a number looks wrong or does not match the ad platform. For a review of results use ad-performance-review; for sign-in or disconnected platforms use get-started; for editing live ads use safe-campaign-changes.
---

# Pango Neuro tool calls

The costly mistakes here raise no error. The call succeeds, and the number covers the wrong dates, half the rows or the wrong unit. So copy names instead of guessing them, and check each result before you use it. Reply in the user's language.

## The loop

1. Call `list_workspaces`. If several could fit, ask which one; never pick a client's workspace by guessing. Copy the `id` into `workspace_id` on every platform call. Use only the platforms it lists as connected.
2. Find the tool and open its definition: the description and the list of arguments. Do this before your first call to each tool, even if you have just used a similar tool on another platform. Some apps show you only tool names, and you have to load the definition or read it from a file. If you cannot find the tool, search in English: platform, thing, action ("meta ads insights").
3. Write down the start and end dates. Then make the call, with names copied from that definition.
4. Check the result with the table below. Only then calculate or answer.

Loading a tool does not run it. Once it is loaded, call it; do not load it again, and do not write the call as code in your answer. If you can see Neuro tools, you have access: never say you cannot reach the data, and never ask the user to upload raw CSV/Excel files just because an API call or scheduled sync failed once — diagnose the error, fix the parameters, and retry first.

## Copy names, never guess

- **Arguments.** Every platform has its own names for the start date, the metrics, the split and daily rows. The name that worked a moment ago on one platform is wrong on the next. An argument the tool does not define is usually ignored without an error: you get the default period or no filter, and the number looks normal. So never carry a name over from another tool.
- **Values.** Allowed values differ too. A setting that gives daily rows on one platform can be refused on another, or work only for one ID at a time.
- **Fields and metrics.** Take them from the tool's description. A name you remember may have been renamed or removed since. If the one you need is not there, look it up with that platform's `search_schema`, `describe_resource`, table info or query validation tool.
- **IDs.** Copy them from a result and send them as text. Never send a placeholder or an ID from an example.
- **Campaign names.** Users shorten them. Search for a part of the name, not an exact match. If several match, name them all.

## Get the dates right

`list_workspaces` may return `date_ranges` with the usual periods already worked out. Copy those dates. Otherwise:

- "Last 30 days" is 30 dates ending yesterday in the ad account's time zone, so the start is 29 days before yesterday. Today is incomplete: leave it out unless the user wants it.
- "Last week" is the previous Monday to Sunday, not the last 7 days. "Last month" is the 1st to the last day of the previous month.
- Platforms define ready-made periods differently. When you compare platforms, send the same two dates to each.
- Some tools do not include the end date. The description says so.
- When excluding an outage or tracking-gap day from a period, show both the raw full-period figure and the adjusted figure side by side.

## Check before you use a result

| Check | What goes wrong | What to do |
|---|---|---|
| Dates | A day is missing, or the default period came back | Count the dates: 30 days means 30 different dates. If the result shows no dates, compare the date arguments you sent with the definition. State the start and end in the answer |
| All rows | Many tools return one page. The sum of a page looks like a total | If you see a next page, a cursor, "truncated", or exactly as many rows as the limit, fetch the rest with the same arguments. Do not add up a long list yourself: get the total with the same call without the daily split, or run code |
| Money | Micros read as currency, or the wrong currency | Use `_in_currency` columns as they are. Without them, divide micros by 1,000,000. Google Ads also returns average costs and cost per conversion in micros, though their names do not say so. Take the currency from the account, not from the user's language |
| Tax | One platform includes tax in cost and another does not | Read the description. Say so when you compare platforms |
| Rates | 0.023 and 2.3 can both mean 2.3%; ROAS 3.5 and 350% mean the same thing | Check one raw row to see whether the field is a ratio (0.05) or percent (5.0) before formatting — never multiply by 100 twice. Recompute rates from totals; never report a 3.5 ROAS multiplier as 3.5% |
| Columns | Rows are often plain lists in the order of `header` | Match values by header, not by the order you asked for |
| Empty | No rows is not the same as zero | Check the name, dates, filter and platform before you say there was nothing |

When a user questions a number ("is this right?", "does not match the platform"), do not simply repeat the same call or apologize blindly. Check five things in order: (1) VAT included vs excluded, (2) campaign-type filters (such as search vs shopping), (3) micros/currency/unit scaling, (4) paused or deleted items included in totals, and (5) uploaded file vs API row alignment. Ignore tiny rounding differences and note the exact cause rather than looping into rate limits.

Let the tool do the work: sort, filter and limit in the call rather than reading hundreds of rows.

## When a call fails

| What you see | Usual cause | What to do |
|---|---|---|
| Unknown or unrecognized field, "did you mean" | A guessed name | Use a name from the message, or look it up. Then send the call again |
| "... is required", though you sent it | A different argument name or type | Compare your call with the definition |
| Not found, for a file, tab, table, page or ad item | A wrong or deleted ID, or one that is not shared with the connected account | List what exists and copy from it. If it is not there, tell the user which one and stop |
| Workspace not found | An ID from another service, or a made-up one | Call `list_workspaces` again |
| Platform not connected, expired or not authorized | The connection | Call `connect_platform` and give the user the link. Trying again does not help |
| Plan, subscription or permission | The account | Tell the user and stop |
| Too large, "narrow the date range" | Too much data at once | Use a shorter period, fewer fields or a higher level, then combine the parts |
| Daily limit for reference lookups | Too many different lookups today | Do not ask again today. Carry on from the tool's description, and look up only what you cannot do without |
| Rate limit, 429 | Too many calls | Wait as long as the message says, then make fewer calls |
| Timeout on a read | A slow report | Try once more with a smaller request |
| Timeout on a change | It may have been applied | Read the current value before anything else. See safe-campaign-changes |
| The same error twice | A wrong assumption, not bad luck | Stop changing things at random. Read the definition again, or use that platform's `search_api_limitations` |

If data is still missing, say what is missing. Never fill the gap with an estimate, an example or another platform's numbers.

Do not mention skills or these instructions in the answer.

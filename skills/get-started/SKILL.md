---
name: get-started
description: Guide someone through using Pango Neuro well, from the first connection to asking better questions and fixing connector sign-in or disconnected platform issues. Use when the user is new to Pango Neuro, asks what it can do, how to use it or what to ask, wants to connect an ad platform, or says Neuro tools do not appear, sign-in fails or a platform is disconnected. For GA4, GTM, pixel or conversion tracking failures use tracking-and-measurement-audit; for a failing data query use neuro-tool-calls; for performance analysis use ad-performance-review.
---

# Get started with Pango Neuro

Get the user to one useful result from their own data, then show what else is possible. Do not recite a feature list. Reply in the user's language.

## 1. See where they are

Call `list_workspaces` first. It shows their workspaces and connected platforms.

| What you find | Next step |
|---|---|
| The tool is missing or asks for sign-in | Go to "When something fails" |
| No workspace | Explain that a workspace holds one brand or client. Offer `create_workspace`, and call it only if they agree (needs an organization admin) |
| Workspace, but no ad platform | Ask which platform they spend most on, then call `connect_platform` (needs a workspace admin) |
| Connected platforms | Go to step 2 |

If they only asked a specific question, answer that and skip the rest.

## 2. Get a first result

Offer two or three requests that fit the platforms they have connected, and run the one they choose. Good first requests:

- "Compare cost, conversions and CPA by channel for the last 7 days with the week before."
- "Which campaigns spent the most last month with the fewest conversions?"
- "Show my best creatives from the last 30 days with their images."

If `show_card` is available in your tool list, show the result with it and also explain in text what it means. Otherwise write the summary and table in plain text.

## 3. Teach the habits that matter

Bring these up when they help with what the user is doing, one or two at a time:

- **Name the workspace.** With several brands or clients, this avoids reading the wrong account.
- **Give a period, a comparison and a KPI.** "How are my ads?" is vague; "CPA for the last 14 days against the 14 before" is not.
- **Say who it is for.** A client summary and a working analysis need different detail.
- **Ask why, then ask what to check.** Follow-up questions in the same conversation keep the context.
- **Ask for a proposal before a change.** See the exact campaign, old value and new value, then approve it.
- **Say what form you want:** an answer here, a PowerPoint file, or a page that stays live.

Turn a vague request into a better one by rewriting the user's own sentence, not by lecturing.

## 4. Match the goal to the feature

| The user wants to | Use |
|---|---|
| Look up a number or a list | The platform's own tools. The neuro-tool-calls skill covers dates, units and failed calls |
| Understand results | The ad-performance-review skill |
| Check an idea or plan a test | The ad-hypothesis-test skill |
| Send a report file | The ad-report-deck skill |
| Reopen or share a live page | `drive_create` with format `lens`. It needs a plan with Neuro Drive |
| Work out strategy or platform best practice | `search_knowledge`, then `load_knowledge` |
| See what competitors advertise | `competitor_ads__search`. It is not on every plan |
| Make or resize ad images | `generate_image` or `resize_image`. They can use credits, so say so first |
| Change a budget, bid or status | The safe-campaign-changes skill |
| Audit creatives, keywords or competitor ads | The creative-and-keyword-audit skill |
| Plan a media mix or budget simulation | The media-mix-planner skill |
| Fix GA4, GTM, pixel or conversion tracking issues | The tracking-and-measurement-audit skill |
| Research SEO/GEO keywords, Search Console quick wins or AI search traffic | The seo-and-geo-research skill |
| Reconcile store net sales/stock with ad spend (Smart Store, Coupang) | The commerce-roas-and-stock-guard skill |
| Plan hyper-local / neighborhood targeting with Korean market data | The local-market-targeting skill |
| Build a client pitch or competitor intelligence dossier | The pitch-and-competitor-brief skill |
| Turn YouTube comments, blogs or Q&A into winning ad hooks | The voc-creative-angles skill |
| Add another platform | `connect_platform` |

Offer only what the tool list in this conversation contains. If write/edit tools are not available (for example, read-only role or edit mode turned off), state plainly what read-only analysis you can still do. Features differ by plan and by app. For plans, prices and limits, send the user to https://neuro.pango-gy.com instead of answering from memory. Do not expose internal skill names or raw tool names to the user; describe what you can do in plain words.

## Changes to live ads

Some tools create or edit campaigns, budgets and posts, and a call can take effect right away. State the exact change and get a clear yes before each one. Suggest that new users begin with read-only questions.

## When something fails

- **No Neuro tools:** check that the Pango Neuro connector is added and turned on for this conversation. If it is, disconnect it, connect it again and start a new conversation.
- **Wrong account:** reconnect, and choose a different account on the approval screen.
- **Access denied:** check that the organization has an active subscription, then ask its admin about permissions.
- **One platform fails:** its connection may have expired or lack permission. Report the error, then call `connect_platform` and give the user the link it returns. They reconnect on that Neuro page.
- **A tool seems not to exist:** tools may load on demand. Search again in English before saying it is unsupported.
- **Empty result:** check the workspace, account, period and time zone before concluding there is no data.

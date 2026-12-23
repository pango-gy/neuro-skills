---
name: ad-report-deck
description: Build a PowerPoint (.pptx) advertising report from live ad data with the Pango Neuro connector, using the team's own design guide. Use when the user asks for a PPT, PPTX or PowerPoint file, or a report in their company design, based on ad results. For an answer in chat use ad-performance-review; not for a report that must keep updating, which is a lens in Neuro Drive.
---

# Ad report deck

Produce a .pptx whose every number comes from fetched data and whose design follows the guide the user picked. Write the deck in the user's language.

Requires an app that can run code and create files.

## Check that a file is the right form

- The numbers must stay current after it is made: make a lens with `drive_create` (format `lens`) instead. A PowerPoint file keeps the numbers it was made with. If the `drive_*` tools are not listed, say that a lens needs a plan with Neuro Drive, and never describe a file as one that updates itself.
- The file is already in Neuro Drive, or the user wants it there to edit with Neuro teammates: use the `drive_*` tools instead of generating a file.
- The user asked for slides without naming a format, and this app has its own slides feature: use that feature, with the data and outline steps below.
- Otherwise continue here.

## 1. Agree on the report

Confirm the workspace (`list_workspaces`), period, comparison period, reader (client, executive or internal team) and the KPI that matters. Ask only for what is missing, in one message.

## 2. Choose the design guide

1. Call `get_pptx_design_guide` with the `workspace_id` and no `guide_id` to list the guides.
2. Show the user the list, including the built-in guides, and ask which one to use. Do not choose for them.
3. Call it again with the chosen `guide_id`, download the bundle and follow it as the source of truth for layout, color and type.

## 3. Collect the data

- Fetch both periods from each platform's reporting tool with the same fields and filters.
- Save the results to a file and build every table and chart from that file, so slides cannot disagree with each other.
- To place ad images or videos, pass their URLs to `get_media_download_urls` and download from the URLs it returns. Ad platform CDNs are often blocked in code environments.

## 4. Outline, then build

Send the outline first when the deck is longer than about five slides. A default order:

1. Cover: client or brand, period
2. Summary: the conclusion and three to four KPIs with change
3. Results by channel
4. What drove the change
5. Creative or keyword highlights
6. Next actions
7. Appendix: definitions, data sources, attribution notes

- One message per slide, written as the title ("CPA fell 12% as search conversions rose", not "CPA").
- Use native, editable PowerPoint tables and charts, not pictures of them.
- Show currency, period and source wherever numbers appear.
- Do not add up conversions from different platforms as if they were unique customers.

## 5. Fonts and checks

1. Call `get_pptx_font_kit` with every font family in the deck.
2. Run its install step, then render every slide to an image and look at each one. Fix overlaps, cut-off text and uneven alignment, then render again.
3. Compare each number on the slides with the saved data.
4. Run the kit's embed step last, right before handing over the file.

If the user wants the finished deck in Neuro Drive, or wants to edit it with their team, upload it with `drive_save_file`. Do not rebuild it there. If that tool is not listed, give them the file to upload themselves.

The file is in Drive only after the upload response returns an `item_id`. If the upload times out, send the same file to the same URL again; it is saved once. A deck in Drive still keeps the numbers it was made with.

When you deliver, list the period, the sources, and anything you assumed or could not fetch.

---
title: "View By — Open Cell Data in a New Worksheet"
url: "https://officeconnectpro.com/reference/whats-new/view-by/"
description: "View By turns a single report cell into a new OfficeConnect report in a separate worksheet — you pick the rows, columns, and hierarchy expansion, and OfficeConnect filters by the cell's remaining elements. Introduced in 2024R1 for OfficeConnect for Financial Management.\n"
tags: ["reporting","fpna","tutorial"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


**View By** lets a report user select an existing report cell and open the data behind it in a new
worksheet as a new report — without disrupting the report they're working in.

It's not new. Workday introduced it in **2024R1** (release date 2024-03-09) as **View By Dimension for
OfficeConnect for Financial Management**, and it's still the fastest way to answer "what makes up this
number?" without rebuilding the report by hand. An earlier version of this page dated it to 2026R1;
that was wrong, and the correction matters if you're deciding whether your tenant has the feature.

{{< warning >}}
View By is documented as an **OfficeConnect for Financial Management** capability. If you're on
OfficeConnect for Adaptive Planning, the ribbon command may not be present — use
[Cell Explorer / Drill Down](/wiki/build-reports/cell-explorer-drill-down/) there instead.
{{< /warning >}}

## What it actually does

Workday's description: report users select an existing report cell to view the data in a new worksheet
as a new report. Using the dimensions available to the report cell, they choose:

- the **rows and columns** for the new report, and
- the **element hierarchy level** to expand the data to.

OfficeConnect then **adds the remaining elements from the cell as filters** to the new report.

That last part is the part people miss. The new worksheet isn't a raw data dump — it's a properly
formed OfficeConnect report, pre-filtered by everything the source cell pinned down.

**What you'll need:**
- OfficeConnect with View By available (2024R1 or later, OfficeConnect for Financial Management)
- A refreshed report with at least one data cell

{{< step n="1" title="Refresh the source report" >}}
View By reads the cell's element references, so refresh first — a stale cell gives you a stale breakout.
{{< /step >}}

{{< step n="2" title="Select the cell you want to break out" >}}
A single click. Don't enter edit mode. The cell can be an intersection, a rollup, or an `n/a` cell —
View By works on the element references, not the resulting value.
{{< /step >}}

{{< step n="3" title="Use View By from the OfficeConnect ribbon" >}}
It opens the data behind the selected cell in a new worksheet as a new report.
{{< /step >}}

{{< step n="4" title="Choose rows, columns, and the expansion level" >}}
Pick which of the cell's dimensions become rows and which become columns, and the hierarchy level to
expand to. This is where the useful decisions happen:

- **Account as rows** → see the leaf accounts contributing to a total
- **Level as rows** → see each cost center's contribution
- **Time as columns** → explode a quarter or year into periods
- **A custom dimension as rows** → break a figure out by project, customer, or product

{{< /step >}}

{{< step n="5" title="Check what was filtered for you" >}}
Every element you didn't promote to a row or column arrives as a filter. Read the filters before you
trust the output — that's what makes this new report *the same question* as the original cell, rather
than a similar-looking one.
{{< /step >}}

{{< step n="6" title="Treat the new sheet as a normal report" >}}
It has its own OfficeConnect formulas and refreshes independently. Sort, filter, and format it freely;
the source report is untouched. Keep it as a permanent tab or delete it when you're done — right-click
the tab, **Delete**.
{{< /step >}}

## Tips and gotchas

- **View By never changes the source cell.** No risk to the report you were working in.
- **Choose the dimension that answers the question.** A cell with eight dimensions has eight possible
  breakouts and most of them are uninteresting.
- **Combine it with Cell Explorer.** Cell Explorer first to see which dimensions are on the cell, then
  View By to break out the one that matters.
- **Security still applies.** Levels and accounts your user can't see won't appear in the new report
  either.
- **It is a report, not a snapshot.** Refresh later and the breakout refreshes too — which is usually
  what you want, and occasionally isn't.

## Result

You have an ad-hoc report answering "what's inside this number?" in a couple of clicks, pre-filtered by
the original cell's context, without touching the formatted source report.

## Next steps

- [Personal Scenarios](/reference/whats-new/personal-scenarios/) — branching a version privately for what-if work
- [Cell Explorer / Drill Down](/wiki/build-reports/cell-explorer-drill-down/) — inspect the elements on a cell


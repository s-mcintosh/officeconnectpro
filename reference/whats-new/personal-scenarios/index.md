---
title: "Personal Scenarios (What-If) — Adaptive Planning"
url: "https://officeconnectpro.com/reference/whats-new/personal-scenarios/"
description: "Workday's personal what-if scenarios — introduced in Adaptive Planning 2024R1 — let a user branch any accessible plan version into a private scenario, change the numbers, compare against the base version, and merge the changes back. Up to 15 scenarios per user.\n"
tags: ["release-notes","adaptive-planning","fpna","tutorial"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


Personal scenarios let you test changes to a plan **without touching the plan version itself**. You
branch from any version you can access, edit the branch, compare it to its base, and merge the changes
back if you decide to keep them.

Workday introduced this in **Adaptive Planning 2024R1** (release date 2024-03-09), not 2026R1 — an
earlier version of this page had the date wrong. It's also not a feature *of the OfficeConnect ribbon*:
scenarios live in Adaptive Planning's **Scenario Manager**, and OfficeConnect is one of the places you
can then read them.

{{< tip >}}
Because scenarios are an Adaptive Planning facility rather than an Excel one, the create/edit/merge
work happens in the browser. Excel is where you *report on* the result.
{{< /tip >}}

**What you'll need:**
- Adaptive Planning 2024R1 or later
- Access to the plan version you want to branch from
- Scenario permissions — **Access Scenario Manager** to see it, **Manage Scenarios** to see *Created By*
  and manage others' scenarios

## What a scenario is

| Property | Scenario | Version |
|---|---|---|
| Who sees it | You (unless you share or have Manage Scenarios) | Anyone with version permissions |
| Where it's created | **Scenarios** in the Adaptive Planning main menu | Version admin |
| What it's based on | Any plan version you can access | — |
| How changes land in the plan | Merged back explicitly | Written directly |

## Create one

{{< step n="1" title="Open Scenarios from the main menu" >}}
The **Scenarios** option opens the **Scenario Manager** page.
{{< /step >}}

{{< step n="2" title="Click Add New" >}}
You can hold up to **15 scenarios in total**. That's a tenant-wide-ish ceiling on your own capacity, not
a per-version allowance — the **Scenario Capacity Usage** column in the toolbar tells you how close you
are.
{{< /step >}}

{{< step n="3" title="Base it on a plan version you can access" >}}
Any version you have permission to is a valid base. A forecast branch for a hiring-freeze test, or a
budget branch for a pricing change, are the usual choices.
{{< /step >}}

{{< step n="4" title="Name it something you'll recognize later" >}}
`HiringFreeze_2026Q3` beats `Scenario_1` once you have several open. The scenario list shows Scenario
Name, Base Version, Created On, Created By (if you hold Manage Scenarios), and the description.
{{< /step >}}

## Find the one you want later

The Scenario Manager toolbar handles the housekeeping:

- **Search** — filters as you type
- **All Versions** — filters the list by base version
- **Scenario Capacity Usage** — scenarios used vs. maximum
- **Trash** — deletes the selected scenarios *and the data changes in them*, permanently

Dynamic tabs on the page reflect what your permissions allow, so a user without Manage Scenarios sees a
narrower view than a modeler.

## Report on a scenario from Excel

Scenarios are supported in reports and dashboards, so you can build a comparison between a scenario and
its base version and analyze the delta.

{{< warning >}}
Before you build a workbook around a scenario, confirm the scenario actually appears in the version list
your OfficeConnect tenant exposes. Version lists are permission- and configuration-driven, and a
scenario that isn't selectable will silently produce `n/a` cells. Check with whoever owns the model.
{{< /warning >}}

A practical pattern once it *is* selectable:

1. Put the **base version** in one column and the **scenario** in the next.
2. Subtract them into a third column — that's the impact of the what-if assumption.
3. Refresh; both versions come back live.

See [Compare Planning Versions](/wiki/build-reports/compare-planning-versions/) for the general version
comparison mechanics.

## Merge changes back

When you've decided the changes are worth keeping, merge them into the plan version. That's the whole
point of scenarios — exploring costs nothing, and adopting costs one explicit action rather than a
re-key.

## Tips

- **Publish the outcome, not the scenario.** A workbook that references your private scenario shows
  `n/a` for anyone who can't see it. If a report needs to circulate, base it on a shared version or copy
  the values out.
- **Clean up.** The Trash option is per-scenario and immediate; scenarios otherwise persist.
- **Use them instead of a shared scratch version.** Granting Input on a shared "working" version is how
  organizations end up with a version list nobody can explain. A personal scenario is the contained
  alternative — see [Write-Back Permissions](/wiki/data-entry-writeback/writeback-permissions/).
- **Scenarios aren't a substitute for governed versions.** For anything multiple people must see, ask
  the model owner for a shared version.

## Limitations

- Requires Adaptive Planning 2024R1 or later
- Capped at 15 scenarios per user
- Governed by scenario permissions, not version permissions
- A scenario can't be converted into a shared version — merge the changes, or rebuild as a version
- Browser workflow: creating and merging happens in Adaptive Planning, not Excel

## Result

You can branch any accessible version into a private what-if, evaluate the impact in Excel, and discard
it or merge it — without adding a single row to the shared version list.

## Next steps

- [View By](/reference/whats-new/view-by/) — break a report cell out into its own report
- [Compare Planning Versions](/wiki/build-reports/compare-planning-versions/) — scenario vs. base patterns
- [Write-Back Permissions](/wiki/data-entry-writeback/writeback-permissions/) — when scenarios beat granting Input


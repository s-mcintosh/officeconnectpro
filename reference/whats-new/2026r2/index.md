---
title: "What's New in Workday OfficeConnect 2026R2"
url: "https://officeconnectpro.com/reference/whats-new/2026r2/"
description: "Workday OfficeConnect 2026R2 (client 2026.209.1020.5640, released September 18, 2026) is the cross-platform release — OfficeConnect now runs on Mac, Windows, and Excel Online through one add-in.\n"
tags: ["release-notes","adaptive-planning","fpna","system-admin","deployment"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


{{< new-in-release version="2026R2" >}}
**Client build 2026.209.1020.5640**, released **September 18, 2026**. The headline change is
**OfficeConnect Cross-Platform** — one Excel add-in that runs on Mac, Windows, and Excel Online.
{{< /new-in-release >}}

This is the first release where OfficeConnect is genuinely platform-agnostic. Everything before 2026R2
was a Windows-only COM/VSTO add-in with no supported Mac or browser story.

## At a glance

| Change | Audience | Action |
|---|---|---|
| **OfficeConnect Cross-Platform** — Mac, Windows, Excel Online | Everyone | Read [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) |
| Windows add-in now requires **Windows 11 or later** | IT admins | Re-check OS baseline before the next deployment wave |
| Reports are interchangeable between the two add-ins | FP&A + IT | No migration needed — [open reports in either add-in](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/open-officeconnect-for-windows-reports-in-officeco.html) |
| Grace period wording published in days, not weeks | IT admins | See [Version Compatibility](/reference/version-compatibility/) |

## The headline change: one add-in, three platforms

Workday now ships **two** add-ins, and they share workbook formats:

| Add-in | Where it runs | Install path |
|---|---|---|
| **OfficeConnect** (Windows) | Excel, Word, PowerPoint on Windows 11+ | `.exe` / MSI-style installer, per-user or per-machine |
| **OfficeConnect Cross-Platform** | Excel on Mac, Windows, and Excel Online | Microsoft 365 add-in — Marketplace or admin center deployment |

Cross-Platform covers the report-building core: create and open reports, refresh sheets, apply and
change elements and labels, adjust report dates, manage worksheet and workbook filters, review
elements on the Review tab, change workbook settings, clear sensitive data, and hide zeros and blanks.

It is not a like-for-like replacement for the Windows add-in. The gaps that matter in practice:

- **No drag and drop.** Apply elements through the task pane **Options** menu or **Apply Elements** on the ribbon.
- **No Word or PowerPoint integration.** OfficeConnect for Word and OfficeConnect for PowerPoint remain Windows-only.
- **Array formulas get converted to text** on refresh, and that conversion can break later actions.
- **No `Clear Data on Save`** — use **Clear Data** on the ribbon before saving, closing, or sharing.
- **Groups can be refreshed but not changed.**
- **Protected workbooks block `Refresh All Sheets`** until protection is removed.
- **Sign-in doesn't carry across workbooks** — click **Sign in** again (no credentials needed).
- **`File Creation Date and Time` / `File Last Modified Date and Time` labels are unsupported.**

Workday recommends Cross-Platform on Mac and Windows, and treats Excel Online as the fallback because
of Excel Online's own performance limits.

Full setup and deployment steps: [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/).

## Windows requirements tightened

The Windows add-in's published requirements now name **Windows 11 or later** and Office 2021, Office
2024, or Office 365 Pro Plus on the Monthly Enterprise Channel. Windows 10 and Office 2016/2019 are no
longer listed. See [System Requirements](/wiki/system-requirements/).

## Grace periods, restated in days

Workday's version history page now states the upgrade windows explicitly:

- **Per-user install:** ends at the earlier of **45 days from the update notification** or **90 days from the release date**.
- **Per-machine install:** ends **90 days from the release date**.

The old "30 days per-user / 60 days per-machine" figures that circulate in community posts are no
longer what the documentation says. See [Check & Update Your Version](/wiki/check-version/).

## Version history

| Client build | Release date |
|---|---|
| 2026.209.1020.5640 | 9/18/2026 |
| 2026.104.3019.3004 | 5/9/2026 |
| 2026.103.0323.4653 | 3/14/2026 |
| 2025.209.1214.3837 | 9/20/2025 |

Note the **May 9, 2026** build — OfficeConnect also ships mid-cycle service releases, not only on the
R1/R2 cadence. Watch the [Workday version history page](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/using-officeconnect/install-and-set-up-officeconnect/urq1636766637598.html)
rather than assuming two updates a year.

## Where OfficeConnect release notes live now

As of 2026R1, Workday's **Adaptive Planning release notes no longer contain OfficeConnect entries** —
the OfficeConnect sections were dropped from that document and moved into the OfficeConnect
documentation itself plus the Release Center. If you were watching the Adaptive Planning What's New PDF
for OfficeConnect changes, you would have seen nothing for the last two releases.

The sources that are actually current:

- **Release Center** on doc.workday.com (filter Release: 2026R2)
- **Reference: Current Version and Version History** for build numbers and dates
- **OfficeConnect Cross-Platform** docs section for capability detail
- **Workday Community** post "Check and Update Your Version of OfficeConnect"

## Next steps

- [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) — deploy the add-in on Mac or Excel Online.
- [Version Compatibility Matrix](/reference/version-compatibility/) — which client works with which tenant.
- [Check & Update Your Version](/wiki/check-version/) — the end-user upgrade flow and grace periods.


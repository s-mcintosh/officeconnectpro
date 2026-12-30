---
title: "Workday OfficeConnect Version Compatibility Matrix"
url: "https://officeconnectpro.com/reference/version-compatibility/"
description: "Which Workday OfficeConnect client builds work with which Adaptive Planning releases, the exact forced-upgrade windows, and which Excel platforms each client supports.\n"
tags: ["reference","upgrade","system-admin","compatibility"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


Workday releases OfficeConnect continuously rather than only at the two big Adaptive Planning releases —
a major build each R1/R2 cycle, plus mid-cycle service releases. Each build prompts users to upgrade,
and older builds are blocked at sign-in once their grace period expires.

This matrix tracks what's compatible right now.

{{< new-in-release version="2026R2" >}}
Currently shipping: **OfficeConnect 2026.209.1020.5640**, released **September 18, 2026**. This is the
**cross-platform** release — one add-in covering Mac, Windows, and Excel Online. See
[What's New in 2026R2](/reference/whats-new/2026r2/).
{{< /new-in-release >}}

## Current client builds

| Client build | Release date | Notes |
|---|---|---|
| **2026.209.1020.5640** | 9/18/2026 | Current. 2026R2 — OfficeConnect Cross-Platform ships for Mac and Excel Online |
| 2026.104.3019.3004 | 5/9/2026 | Mid-cycle service release |
| 2026.103.0323.4653 | 3/14/2026 | 2026R1 |
| 2025.209.1214.3837 | 9/20/2025 | 2025R2 |
| 2025.102.1819.1857 | 3/15/2025 | 2025R1 — introduced write-back |
| 2024.209.1006.0116 | 9/21/2024 | 2024R2 |

A new build becomes downloadable after midnight PT on the day *after* its release date. The authoritative
list is Workday's [Reference: Current Version and Version History](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/using-officeconnect/install-and-set-up-officeconnect/urq1636766637598.html) —
Workday states on that page that the table may lag, and points to the Workday Community post
"Check and Update Your Version of OfficeConnect" for the very latest.

## Support matrix

| Workday release | OfficeConnect client | Status |
|---|---|---|
| **2026R2** | 2026.209.1020.5640 | Current — fully supported |
| **2026R1** | 2026R1 build or later | Supported with grace period |
| **2025R2** | 2025R2 or later | Outside grace window — clients blocked at sign-in |
| **2025R1** | 2025R1 or later | Outside grace window — clients blocked at sign-in |
| **2024R2** and earlier | — | Unsupported |

## Forced-upgrade grace periods

Grace periods are counted **from the release date**, not from the day your tenant adopts the build —
and the window differs by install model.

| Install model | Grace period ends | Notification behavior |
|---|---|---|
| **Per-user** (current-user install) | Earlier of **45 days from the update notification** or **90 days from the release date** | Users are prompted at sign-in |
| **Per-machine** (all-users install) | **90 days from the release date** | For the first 45 days only local administrators are notified; after day 45 all users see daily prompts |

Plan upgrade waves against the release date, and give your managed-deployment pipeline enough lead time
to land the new build before day 45 — that's when non-admin users start seeing prompts on a per-machine
install.

{{< warning >}}
If your runbook still says "30 days per-user / 60 days per-machine," it's out of date. Those figures no
longer match Workday's published version-history page.
{{< /warning >}}

## Platform support

OfficeConnect is now **two** add-ins. Which one you get depends on the platform, not on the Workday
release.

| Platform | Windows add-in (**OfficeConnect**) | **OfficeConnect Cross-Platform** |
|---|---|---|
| Excel on Windows 11+ | Full support | Supported |
| Excel on Windows 10 | Not listed in current requirements | Supported |
| Excel on Mac (Microsoft 365) | **Not supported** | Full support |
| Excel 2019+ on Mac | Not supported | Supported |
| Excel on the web / Excel Online | Not supported | Supported, with performance caveats |
| Word (Windows) | Full support | Not available |
| PowerPoint (Windows) | Full support | Not available |
| Excel mobile (iOS/Android) | Not supported | Not supported |

See [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) for deployment steps and the
full limitation list.

## Windows add-in requirements

| Requirement | Supported |
|---|---|
| Operating system | Microsoft Windows 11 or later; server/desktop virtualization such as Remote Desktop Services. **macOS is not supported.** |
| Microsoft Office | Office 2021, Office 2024, Office 365 Pro Plus (32- or 64-bit), on the **Monthly Enterprise Channel**; 64-bit recommended |
| Memory | 8 GB minimum |
| Language / regional settings | English |
| Prerequisites | .NET Framework 4.8, Visual Studio 2010 Tools for Office Runtime, Workday Event Log Components |
| First install | Windows administrative permissions (or IT pre-installs the prerequisites) |

## Feature-by-release table

| Feature | First shipped | Notes |
|---|---|---|
| OfficeConnect Cross-Platform (Mac, Excel Online) | 2026R2 | Microsoft 365 add-in; no drag and drop, no Word/PowerPoint |
| Mid-cycle service releases | 2026 (May build) | Client updates are no longer tied to R1/R2 only |
| Write Back to Adaptive Planning | 2025R1 | Windows add-in; tenant model must accept input at valid leaf intersections; requires Input permission |
| Reference ID label type (OCFM) | 2025R2 | Delivered then reverted to Internal in 2026R1 — don't build reports on it |
| View By (view cell data in new worksheet) | 2024R1 | OfficeConnect for Financial Management; the source cell stays intact and its remaining elements become filters on the new report — see [View By](/reference/whats-new/view-by/) |
| OfficeConnect for Word | Long-standing | Windows only |
| OfficeConnect for PowerPoint | Long-standing | Windows only |
| Cell Explorer / Show Details | Long-standing | Behavior changes most releases — check release notes |
| Repeating reports | Long-standing | Performance improves incrementally each release |

## Where OfficeConnect release notes live

Since 2026R1, the **Adaptive Planning "What's New" release notes contain no OfficeConnect entries at
all** — that document stopped covering the add-in. Watching it for OfficeConnect changes is a dead end.

Current sources, in order of reliability:

1. **Release Center** on doc.workday.com — filter by release (e.g. 2026R2) and product
2. **Reference: Current Version and Version History** — build numbers and release dates
3. **OfficeConnect Cross-Platform** docs — capability and limitation detail, updated continuously
4. **Workday Community** — "Check and Update Your Version of OfficeConnect"

## How this page is maintained

This page is updated when any of these change:

1. **A new client build appears** in Workday's version history → add the row, flip the previous build to grace period.
2. **A grace period expires** → move the affected release to "outside grace window."
3. **Platform requirements change** → update the platform support and Windows requirement tables.
4. **A new add-in or platform ships** → add a section and a feature-table row.

The site's [maintenance checklist](https://github.com/s-mcintosh/officeconnectpro/blob/main/MAINTENANCE.md)
lists the URLs to check and the cadence.

## What to check before an upgrade

- **Pilot the new build on 5-10 users for 2 weeks** before broad rollout.
- **Re-check tenant-side compatibility.** Workday occasionally requires the new client for a tenant-side feature.
- **Re-validate add-in conflicts.** Each release can change Excel hook behavior — see [think-cell Conflict](/reference/troubleshoot/think-cell-conflict/).
- **Update Intune/SCCM packages.** Bump the app version so deployment systems recognize the upgrade — see [Intune Win32 Packaging](/wiki/admin/deploy/intune-win32/) and [SCCM/MECM Deployment](/wiki/admin/deploy/sccm-mecm/).
- **Decide the add-in per platform.** If you're adding Mac or Excel Online users, provision Cross-Platform through the Microsoft 365 admin center instead of shipping them the Windows installer.

## End-user upgrade flow

End users hit the forced-upgrade prompt at sign-in once their grace period expires. They can either:

- Run the installer themselves (per [Install for End Users](/wiki/install-end-user/))
- Wait for the IT-managed deployment to push the new version automatically
- For Cross-Platform users, let the Microsoft 365 admin center update the add-in centrally

See [Check & Update Your Version](/wiki/check-version/) for the end-user-facing flow.

## Result

You can answer the "is this build still supported?" question in seconds, plan upgrade waves around the
real grace periods, and pick the correct add-in for every platform in your finance team.

## Next steps

- [What's New in 2026R2](/reference/whats-new/2026r2/) — the cross-platform release.
- [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) — Mac and Excel Online deployment.
- [Check & Update Your Version](/wiki/check-version/) — end-user upgrade flow.


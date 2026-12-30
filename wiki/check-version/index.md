---
title: "Check \u0026 Update Your Version"
url: "https://officeconnectpro.com/wiki/check-version/"
description: "How to check which OfficeConnect build you have, how long before the old build is blocked at sign-in, and how to update on Windows, Mac, or Excel Online.\n"
tags: ["upgrade","system-admin","how-to"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


Keeping OfficeConnect up to date is important — **a workbook saved with a newer build can't be opened or
changed by people on an older build**. Check your version regularly and update as a team.

{{< new-in-release version="2026R2" >}}
Current build: **2026.209.1020.5640**, released **September 18, 2026**. Workday also ships mid-cycle
service releases, so check the version page rather than assuming two updates a year.
{{< /new-in-release >}}

## Check your current version

{{< step n="1" title="Open Excel and click the OfficeConnect tab" >}}
The OfficeConnect tab appears in the Excel ribbon after installation.
{{< /step >}}

{{< step n="2" title="Open the Help menu" >}}
In the OfficeConnect tab, click the **Help** drop-down.
{{< /step >}}

{{< step n="3" title="Click About" >}}
The About dialog shows your current version number (e.g., `2026.209.1020.5640`).
{{< /step >}}

## Understand the version number

OfficeConnect version numbers look like `2026.209.1020.5640`:

- The **first group** is the year (`2026`).
- The **second group** identifies the build series within that year — `103` and `104` builds came from
  the 2026R1 cycle, `209` from the 2026R2 cycle.
- The **last two groups** are build identifiers. They don't map to a calendar date you can read off, so
  don't try to date a build from the number.

Practically: match the full number against Workday's
[version history page](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/using-officeconnect/install-and-set-up-officeconnect/urq1636766637598.html)
rather than interpreting the digits.

## How long you have before the old build is blocked

Grace periods run **from the release date**, and differ by install model:

| Install model | Grace period ends |
|---|---|
| **Per-user** install | Earlier of **45 days from the update notification** or **90 days from the release date** |
| **Per-machine** install | **90 days from the release date** |

On a per-machine install, only local administrators see the prompt for the first 45 days. After day 45,
every user starts seeing daily notifications. That's the window to have your managed deployment land the
new build.

Once the grace period ends, the old build is blocked at sign-in until it's updated.

## Update OfficeConnect (Windows)

OfficeConnect checks for updates automatically when you sign in. If a newer build is available, you're
prompted to install it.

To update manually:

1. In the OfficeConnect tab, open **Help → Check for Update**, or
2. Download the latest installer from **Product Downloads** in your Workday Adaptive Planning instance and run it — it upgrades in place.

Per-user installs can be updated without administrative permissions. Per-machine installs need local
administrator rights.

## Update OfficeConnect Cross-Platform (Mac / Excel Online)

There's no installer. Cross-Platform is a Microsoft 365 add-in, so it updates in place:

- **Self-installed users:** Excel picks up the new add-in version automatically. Clearing the Office
  cache (or removing and re-adding the add-in) forces a refresh if it looks stale.
- **Centrally deployed users:** the Microsoft 365 admin center pushes the updated add-in to the assigned
  groups — users don't act at all.

{{< admin-note >}}
Coordinate updates across your team. A workbook saved with a newer build can't be opened by users on an
older build, and that applies across both add-ins — a Windows user and a Mac user must be on comparable
builds to share reports cleanly.
{{< /admin-note >}}

## Next steps

→ [Version Compatibility Matrix](/reference/version-compatibility/) — client builds, grace periods, platform support.

→ [Sign in and create your first tenant](/wiki/admin/configure/sign-in-create-tenant/)


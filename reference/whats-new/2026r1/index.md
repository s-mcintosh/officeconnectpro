---
title: "What's New in Workday OfficeConnect 2026R1"
url: "https://officeconnectpro.com/reference/whats-new/2026r1/"
description: "OfficeConnect 2026R1 — build 2026.103.0323.4653 released March 14, 2026, followed by a mid-cycle build on May 9, 2026. What the release means for your upgrade window, and where OfficeConnect release notes moved.\n"
tags: ["release-notes","adaptive-planning","fpna","system-admin"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


{{< new-in-release version="2026R1" >}}
Released **March 14, 2026** as build **2026.103.0323.4653**. A second build —
**2026.104.3019.3004** — followed on **May 9, 2026**.
{{< /new-in-release >}}

## What shipped

| Build | Date | Note |
|---|---|---|
| 2026.103.0323.4653 | 3/14/2026 | The 2026R1 cycle build |
| 2026.104.3019.3004 | 5/9/2026 | Mid-cycle service release — the build most users were actually prompted to install |

The May build is the one that matters for planning. It established that OfficeConnect client updates are
**not** pinned to the March/September Adaptive Planning cadence — a mid-cycle build landed two months
after R1 with no corresponding Adaptive Planning release.

## What changed structurally

This is the release where **Workday's Adaptive Planning release notes stopped containing OfficeConnect
entries**. The 2026R1 and 2026R2 versions of that document contain no OfficeConnect sections at all,
after years of carrying them.

If you were watching that PDF for OfficeConnect changes, this is the release where it silently stopped
working as a source. See [Where OfficeConnect release notes live](/reference/version-compatibility/#where-officeconnect-release-notes-live)
for what replaced it.

## The upgrade window

Every OfficeConnect release starts a grace period after which the prior build is blocked at sign-in.
Workday's version-history page states the windows explicitly:

- **Per-user install:** ends at the earlier of **45 days from the update notification** or **90 days from the release date**
- **Per-machine install:** ends **90 days from the release date**

Older guidance quoting 30 and 60 days is out of date. See
[Check & Update Your Version](/wiki/check-version/).

## A correction about View By and personal scenarios

Earlier versions of this page described **View By** and **personal what-if scenarios** as new in
2026R1. They weren't, and Workday's release notes don't support the claim:

- **View By** (View By Dimension for OfficeConnect for Financial Management) shipped in **2024R1**,
  release date 2024-03-09. See [View By](/reference/whats-new/view-by/).
- **Personal scenarios** shipped in **Adaptive Planning 2024R1**, same release date, as a Scenario
  Manager feature rather than an OfficeConnect one. See
  [Personal Scenarios](/reference/whats-new/personal-scenarios/).

Both pages have been rewritten with the correct dates and mechanics.

## Compatibility

For the current platform matrix — including the differences between the Windows add-in and
OfficeConnect Cross-Platform — use [Version Compatibility](/reference/version-compatibility/) rather than
a per-release snapshot, which goes stale within weeks.

## Next steps

- [What's New in 2026R2](/reference/whats-new/2026r2/) — the cross-platform release that followed
- [Version Compatibility Matrix](/reference/version-compatibility/) — builds, grace periods, platform support
- [Check & Update Your Version](/wiki/check-version/) — the end-user upgrade flow


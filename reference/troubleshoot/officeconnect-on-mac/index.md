---
title: "OfficeConnect on Mac"
url: "https://officeconnectpro.com/reference/troubleshoot/officeconnect-on-mac/"
description: "How to run OfficeConnect on a Mac with OfficeConnect Cross-Platform — setup, what works, what doesn't, and how it differs from the Windows desktop add-in.\n"
tags: ["adaptive-planning","fpna","system-admin","how-to","mac"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


On a Mac you don't install the Workday desktop add-in — Workday doesn't ship it for macOS. You use
**OfficeConnect Cross-Platform**, a Microsoft 365 Excel add-in that runs on Mac, Windows, and Excel
Online and reads the same workbooks as the Windows add-in.

That's the important correction to the older advice on this page: OfficeConnect on a Mac is a
JavaScript add-in, not a port of the COM/VSTO add-in, and a handful of Windows capabilities don't exist
in it.

**What you'll need:**
- Excel 2019 or later on Mac, or Excel for Mac with a Microsoft 365 subscription
- A Workday Account with access to your Adaptive Planning tenant
- Microsoft 365 admin center access if IT deploys add-ins centrally for you

---

## 1. Install OfficeConnect Cross-Platform

{{< step n="1" title="Open Excel for Mac" >}}
Sign in with your Microsoft 365 account if prompted.
{{< /step >}}

{{< step n="2" title="Go to Home → Add-ins" >}}
Search the Add-ins store for **OfficeConnect** and install it. If your IT admin deployed it centrally,
it may already be listed — check before installing a second copy.
{{< /step >}}

{{< step n="3" title="Confirm the OfficeConnect tab appears" >}}
The add-in adds an OfficeConnect tab to the Excel ribbon. If it doesn't appear, close and reopen Excel.
{{< /step >}}

If the add-in store is blocked in your tenant, IT has to deploy it from the Microsoft 365 admin center.
See [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/).

## 2. Sign in

Click the **OfficeConnect** tab, then **Sign In**. A browser window opens for authentication — either
Workday SSO or Adaptive Planning credentials, depending on how your tenant was added.

Two things to know:

- **Sign-in doesn't carry between workbooks.** Opening a second workbook shows a **Sign in** button;
  click it and you won't be asked for credentials again.
- **A Windows client ID won't work here.** Cross-Platform needs its own OAuth client registration. If
  sign-in fails in a way that looks like bad credentials, check this first.

See [Sign In & Create a Tenant](/wiki/admin/configure/sign-in-create-tenant/) for tenant setup, and the
Workday docs for the two Cross-Platform paths:
[Adaptive sign-in](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/add-tenants-in-officeconnect-cross-platform--adapt.html) and
[Workday SSO](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/add-tenants-in-officeconnect-cross-platform--workd.html).

## 3. Build and refresh reports

Opening, changing, and refreshing existing reports works. Creating new reports works. The one habit you
have to change is element placement:

- **There is no drag and drop.** Apply elements through the **Options** menu in the task pane, or use
  **Apply Elements** on the ribbon.
- Everything else — elements and labels, report dates, absolute vs. relative time elements, worksheet
  and workbook filters, the Review tab, workbook settings, hide zeros and blanks, explore selection —
  works the way it does on Windows.

The tutorials in the FP&A and Financials sections of this site apply as written, with drag-and-drop
steps replaced by Apply Elements.

## 4. What you give up versus Windows

| Capability | Mac (Cross-Platform) | Windows (desktop add-in) |
|---|---|---|
| Word reporting (OfficeConnect for Word) | Not available | Yes |
| PowerPoint reporting (OfficeConnect for PowerPoint) | Not available | Yes |
| Drag and drop to apply elements | No — Options menu / Apply Elements | Yes |
| Array formulas | Converted to text on refresh | Supported |
| `Clear Data on Save` | Not available — use Clear Data on the ribbon | Yes |
| Changing groups | Refresh only, no edits | Yes |
| Protected workbooks | Block `Refresh All Sheets` | Yes |
| File creation / last-modified timestamp labels | Not supported | Yes |
| Power Automate Desktop automation | Not available | Yes |

If you need Word or PowerPoint reporting from a Mac, you need a Windows environment — see
[Mac VDI Workflow](/reference/troubleshoot/mac-vdi-workflow/).

## 5. Common Mac-specific issues

**The OfficeConnect tab doesn't appear after install:**
Close and reopen Excel completely. Check **Home → Add-ins** and confirm OfficeConnect is installed and
enabled. If IT deploys it centrally, your account may not be in the assigned group. See also
[Task Pane Not Displaying](/reference/troubleshoot/task-pane-not-displaying/).

**Sign-in opens a browser and never comes back:**
macOS may block the authentication pop-up. Check the Safari pop-up blocker, or confirm the tenant was
added with the right authentication model — Adaptive Planning sign-in and Workday SSO are separate
setups and mixing them up fails quietly. See
[Authentication Token Errors](/reference/troubleshoot/authentication-token-errors/).

**Refresh is slower than on Windows:**
The Mac add-in runs in a JavaScript sandbox, which adds overhead compared to the COM-based Windows
add-in. Reduce element counts and refresh the current sheet instead of all sheets — see
[Reduce Element Count](/wiki/performance/reduce-element-count/) and
[Optimize Performance for Large Models](/wiki/performance/optimize-performance/).

**Array formulas broke after a refresh:**
Cross-Platform converted them to text. This is a known limitation, not a bug — restore from a copy and
avoid array formulas in any report that Mac users will refresh.

## Result

You have a working OfficeConnect path on macOS, a clear list of what you give up versus Windows, and
you know exactly when you need a VDI session instead.

## Next steps

- [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) — full setup, deployment, and limitations
- [Mac VDI Workflow](/reference/troubleshoot/mac-vdi-workflow/) — for Word and PowerPoint reporting from a Mac
- [Version Compatibility Matrix](/reference/version-compatibility/) — which build works with which tenant


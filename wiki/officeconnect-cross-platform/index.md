---
title: "OfficeConnect Cross-Platform (Mac, Windows, Excel Online)"
url: "https://officeconnectpro.com/wiki/officeconnect-cross-platform/"
description: "Deploy and use OfficeConnect Cross-Platform — the Microsoft 365 add-in that runs Workday OfficeConnect reports on Mac, Windows, and Excel Online, including its limitations and how it differs from the Windows add-in.\n"
tags: ["deployment","system-admin","fpna","how-to","microsoft-365"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


OfficeConnect Cross-Platform is a Microsoft 365 Excel add-in. It connects to Workday Adaptive Planning
and builds reports on **Mac, Windows, and Excel Online** through one interface — the first time
OfficeConnect has been available outside Windows.

It shares the workbook format with the Windows add-in: a workbook built in one can be opened,
changed, and refreshed in the other. Different people in the same organization can be on different
add-ins and still collaborate on the same files.

**What you'll need:**
- A Workday Adaptive Planning tenant with the OfficeConnect entitlement
- Microsoft 365 Excel (Windows, Mac, or Excel Online)
- Someone with **Microsoft 365 admin center** access if you're deploying centrally

{{< warning >}}
Cross-Platform is not a drop-in replacement for the Windows add-in. It has **no drag and drop, no Word
or PowerPoint integration, and no `Clear Data on Save`**. Read [Limitations](#limitations) before you
roll it out to a team that builds board books.
{{< /warning >}}

## Which add-in should you use?

| If you need… | Use |
|---|---|
| Word or PowerPoint reporting | **OfficeConnect for Windows** — Word/PowerPoint integration is Windows-only |
| Drag-and-drop element building | **OfficeConnect for Windows** |
| Write-back from Excel | **OfficeConnect for Windows** (verify tenant-side support first) |
| To work on a Mac | **OfficeConnect Cross-Platform** — the Windows add-in doesn't support macOS |
| To work in Excel Online / a browser-only device | **OfficeConnect Cross-Platform**, with the Excel Online performance caveat |
| Reports to be interchangeable across your team | Either — both read the same workbooks |

Workday's own recommendation: use Cross-Platform on **Mac and Windows**, and treat **Excel Online** as
the fallback because Excel Online has performance limitations and is slower.

## 1. Deploy the add-in

Two paths, depending on your Microsoft 365 posture.

### Self-service install (user does it)

1. Open Excel and select **Home → Add-ins**.
2. Search for **OfficeConnect** and install it.
3. The **OfficeConnect** tab appears on the ribbon.

Users can also install it directly from the
[Microsoft Marketplace listing](https://marketplace.microsoft.com/en-us/product/office/wa200009251).

### Central deployment (admin does it)

If your organization blocks the add-in store or manages add-ins centrally:

1. Sign in to the **Microsoft 365 admin center**.
2. Deploy the **OfficeConnect Cross-Platform** add-in.
3. Assign it to specific users or groups.
4. The **OfficeConnect** tab appears in Excel for everyone the add-in is assigned to.

{{< admin-note >}}
Deploying centrally is the right call for finance teams. It guarantees everyone picks up the same
add-in version and keeps the add-in out of the store for users who shouldn't be installing anything
themselves.
{{< /admin-note >}}

## 2. Add your tenant

Cross-Platform supports both authentication models, and the steps differ:

- **Adaptive Planning sign-in** — tenant name and Adaptive Planning credentials.
- **Workday single sign-on** — federated Workday SSO.

After you save tenant information, the add-in keeps the connection.

{{< warning >}}
You **can't reuse an OfficeConnect for Windows client ID** for Cross-Platform. If your organization
registered an OAuth client for the Windows add-in, request or register a separate one for
Cross-Platform during setup — otherwise sign-in fails in a way that looks like a credential problem.
{{< /warning >}}

Deep dives from Workday:

- [Add Tenants in OfficeConnect Cross-Platform (Adaptive sign-in)](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/add-tenants-in-officeconnect-cross-platform--adapt.html)
- [Add Tenants in OfficeConnect Cross-Platform (Workday SSO)](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/add-tenants-in-officeconnect-cross-platform--workd.html)

## 3. Open an existing report

You don't need to rebuild anything. Open the workbook, select **OfficeConnect** on the Excel ribbon,
and sign in to the tenant. Existing OfficeConnect reports open, change, and refresh as-is.

{{< step n="1" title="Open the workbook" >}}
Any workbook built with the Windows add-in can be opened in Cross-Platform.
{{< /step >}}

{{< step n="2" title="Select OfficeConnect on the ribbon" >}}
This is the add-in tab, not a separate application.
{{< /step >}}

{{< step n="3" title="Sign in to the tenant" >}}
Sign-in status doesn't carry between workbooks — when you open a second workbook, click **Sign in**
again. You won't be asked for credentials a second time.
{{< /step >}}

## 4. Apply elements without dragging

Cross-Platform has no drag and drop. To apply a reporting element:

- Use the **Options** menu in the task pane, or
- Use **Apply Elements** on the ribbon.

Everything else — refresh current sheet or all sheets, change or delete elements and labels, adjust
report dates, absolute vs. relative time elements, worksheet and workbook filters, the Review tab,
workbook settings, clear sensitive data, hide zeros and blanks, explore selection — works the same way
it does on Windows.

## Limitations

| Area | Limitation | What to do |
|---|---|---|
| **Refresh** | Array formulas are converted to text during refresh, which can break them during refresh, **Clear Data**, and other actions | Don't use array formulas; duplicate the workbook before opening it in Cross-Platform in case formulas are lost |
| **Clear data** | `Clear Data on Save` isn't available | Use **Clear Data** on the ribbon before saving, closing, or sharing |
| **Groups** | Groups can be refreshed but not changed | Make group changes in the Windows add-in |
| **Protected workbooks** | `Refresh All Sheets` is unavailable while any worksheet is protected | Remove protection, or refresh unprotected sheets individually |
| **Multiple workbooks** | Sign-in doesn't carry from one workbook to another | Click **Sign in** again — no credentials re-entry needed |
| **Labels** | `File Creation Date and Time` and `File Last Modified Date and Time` aren't supported | Avoid these labels in Cross-Platform reports |
| **Task pane** | Size and position may not be remembered, depending on Excel version (Microsoft limitation) | — |
| **Word / PowerPoint** | Not available in Cross-Platform | Use OfficeConnect for Windows for Word and PowerPoint |

## Performance notes for Excel Online

Workday's guidance is to prefer the desktop app. If your team has no choice but to work in the browser:

- Keep workbook element counts low — see [Reduce Element Count](/wiki/performance/reduce-element-count/)
- Refresh the current sheet rather than all sheets
- Avoid protected workbooks — protection disables `Refresh All Sheets` entirely
- Expect refresh to be slower than desktop Excel; the gap widens with workbook size

## Result

You can hand a Mac user, a Chromebook user, or a locked-down desktop a working OfficeConnect report —
without a Windows VM, a VDI session, or a rebuild — and you know exactly which capabilities they lose
in exchange.

## Next steps

- [Version Compatibility Matrix](/reference/version-compatibility/) — client builds, grace periods, and Excel support
- [Deploy Tenants via Registry](/wiki/admin/deploy/deploy-tenants-registry/) — the Windows-side equivalent of tenant provisioning
- [Workday's setup considerations for Cross-Platform](https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/setup-considerations--officeconnect-cross-platform.html) — the authoritative reference


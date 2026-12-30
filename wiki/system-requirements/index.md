---
title: "System Requirements"
url: "https://officeconnectpro.com/wiki/system-requirements/"
description: "Hardware and software prerequisites before installing OfficeConnect — Windows 11 requirements for the desktop add-in, and the Microsoft 365 path for Mac and Excel Online.\n"
tags: ["deployment","system-admin","reference"]
date: "0001-01-01"
lastmod: "2026-12-29"
---


There are two OfficeConnect add-ins now, and they have different requirements. Pick the one that
matches the platform you're installing on.

| You're installing on… | Add-in | Requirement summary |
|---|---|---|
| Excel on Windows | **OfficeConnect** (desktop installer) | Windows 11+, Office 2021/2024/365 MEC, 8 GB RAM |
| Excel on Mac, or Excel Online | **OfficeConnect Cross-Platform** (Microsoft 365 add-in) | Microsoft 365 Excel, nothing to install separately |

## Windows desktop add-in

### Required software

All of the following must be present before running the OfficeConnect installer:

| Software | Notes |
|---|---|
| **Windows 11 or later** | Windows 10 is not listed in current Workday requirements |
| **Microsoft .NET Framework 4.8** | [Download from Microsoft](https://dotnet.microsoft.com/download/dotnet-framework/net48) |
| **Visual Studio 2010 Tools for Office Runtime** | VSTO runtime — must be installed beforehand |
| **Workday Event Log Components** | Installed by the OfficeConnect setup wizard if you have admin rights; also [available separately](https://clickonce.adaptiveinsights.com/WorkdayEventLogComponentsSetup.exe) |

> **Tip:** If you have administrator rights on your machine, the per-user installer handles prerequisites
> automatically. If you don't, ask your IT team to install them first — that also removes the admin prompt
> from the user's install.

### Microsoft Office

- **Office 2021**, **Office 2024**, or **Microsoft 365 Pro Plus** (32-bit or 64-bit)
- Installed on the **Monthly Enterprise Channel**
- 64-bit Excel is recommended, and matters most for large reports with many Show Details rows
- Word and PowerPoint integration requires the desktop Office apps on Windows

> **Warning:** Office 2016 and Office 2019 are no longer listed in Workday's OfficeConnect requirements.
> If your fleet still runs them, treat an upgrade as a prerequisite, not a nice-to-have.

### Operating system and hardware

- **Windows 11 or later**
- Server/desktop virtualization environments such as Remote Desktop Services are supported
- **macOS is not supported** by the desktop add-in — use [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) instead
- **8 GB RAM minimum**
- English language and English regional settings

### Permissions

- First-time install requires **Windows administrative permissions** (unless IT pre-installs prerequisites)
- Per-machine installs require local administrator rights
- Per-user installs can be updated later without admin rights

## Mac and Excel Online

There is nothing to download. OfficeConnect Cross-Platform is a Microsoft 365 add-in:

1. Open Excel (desktop on Mac/Windows, or Excel Online).
2. **Home → Add-ins**, search for **OfficeConnect**, install.
3. If your organization blocks the add-in store, IT deploys it from the Microsoft 365 admin center.

Supported: Excel 2019 or later on Mac, Excel on Mac (Microsoft 365), Excel on the web, Excel on
Windows (Microsoft 365). Not supported: Excel mobile on iOS or Android.

Full deployment guide and limitation list: [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/).

## Network

- HTTPS access to your Workday Adaptive Planning instance
- If your organization uses a proxy or network filtering, work with IT to allowlist the Workday API endpoints
- Cross-Platform users also need access to the Microsoft 365 add-in service — a blocked add-in store
  means central deployment is the only path

## Next steps

→ [Install OfficeConnect as an End User](/wiki/install-end-user/) if you're setting up your own Windows machine.

→ [Install OfficeConnect as an IT Admin](/wiki/install-admin/) if you're deploying the desktop add-in to multiple users.

→ [OfficeConnect Cross-Platform](/wiki/officeconnect-cross-platform/) if you're covering Mac or browser users.


# Keeping this site current

OfficeConnect changes more often than twice a year — Workday ships the desktop add-in on the R1/R2
cadence **plus mid-cycle service releases**, and the Cross-Platform add-in updates continuously through
Microsoft 365. This file lists where the facts on this site come from, so "update the site" is a
checklist instead of a research project.

## Source of truth (check in this order)

| # | Source | URL | What it gives you |
|---|---|---|---|
| 1 | Reference: Current Version and Version History | https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/using-officeconnect/install-and-set-up-officeconnect/urq1636766637598.html | Current build number, release dates, grace-period rules |
| 2 | Release Center | https://doc.workday.com/en-us/home.html | Per-release release notes, filterable by product and release |
| 3 | Setup Considerations: OfficeConnect Cross-Platform | https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/officeconnect-cross-platform/setup-considerations--officeconnect-cross-platform.html | Cross-Platform capabilities, limitations, deployment |
| 4 | Reference: OfficeConnect Technical Requirements | https://doc.workday.com/adaptive-planning/en-us/workday-adaptive-planning-documentation/officeconnect-reports/using-officeconnect/install-and-set-up-officeconnect/tns1623709775862.html | OS, Office, hardware requirements |
| 5 | Microsoft Marketplace listing | https://marketplace.microsoft.com/en-us/product/office/wa200009251 | Which Excel platforms the add-in runs on |
| 6 | Workday Community — "Check and Update Your Version of OfficeConnect" | https://community.workday.com/node/772681 | Builds that beat the docs (Workday says the table can lag) |

### Do not use as a source

- **The Adaptive Planning "What's New" PDF** (`Adaptive-Planning-Whats-New.pdf`) — as of 2026R1 it
  contains **zero OfficeConnect entries**. It stopped covering the add-in. Watching it is a dead end.
- **Community blog posts and consultant summaries** — useful for leads, not for facts. Two 2026 posts
  attribute View By to different releases.

## What changes and where it lands

| Change | Pages to update |
|---|---|
| New client build | `content/reference/version-compatibility.md` (build + support matrix), `content/wiki/check-version.md` (current build) |
| New release with features | `content/reference/whats-new/<release>.md` + `content/reference/whats-new/_index.md` |
| Grace period / upgrade policy change | `content/reference/version-compatibility.md`, `content/wiki/check-version.md` |
| OS / Office requirement change | `content/wiki/system-requirements.md`, plus the platform tables in `content/reference/version-compatibility.md` |
| New platform (Mac, web, mobile) | `content/wiki/officeconnect-cross-platform.md`, `content/reference/troubleshoot/officeconnect-on-mac.md`, both compatibility tables |
| New add-in capability | `content/wiki/officeconnect-cross-platform.md` limitation table, feature table in version compatibility |

## Cadence

- **Every March and September** (R1/R2 production dates) — full pass over every page in the table above.
- **Monthly** — check source #1 for a mid-cycle build. 2026 had one (2026.104.3019.3004, 5/9/2026).
- **When Workday announces a release date** — add a "Preview" row to the support matrix.
- **Ongoing** — Cross-Platform docs are updated continuously; source #3 changes without a release number.

## Local verification (required before pushing)

The build must be clean before anything ships — a broken shortcode or front-matter field takes the whole
site down, not just one page.

```bash
npm ci
hugo --minify            # must complete with 0 errors
hugo server              # spot-check /reference/whats-new/2026r2/ and /wiki/officeconnect-cross-platform/
```

CI pins **Hugo 0.161.1 extended** and builds on push to `main`, publishing to GitHub Pages. Match that
version locally so a local pass means CI will pass.

## Editorial rules

- Cite the Workday page inline when a number, date, or limitation matters — readers should be able to
  verify a claim without trusting the site.
- Never state a version number or date that isn't in source #1.
- If sources disagree, say so in the page rather than picking one silently.
- Version numbers are `YYYY.NNNN.NNNN.NNNN` — copy them verbatim, never reconstruct them.

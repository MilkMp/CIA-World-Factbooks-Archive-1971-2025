---
title: "CIA World Factbook Archive 1971-2025"
subtitle: "Executive Summary | Release v4.0 | Draft of 27 December 2026"
date: "27 December 2026"
---

## Purpose and scope

The CIA World Factbook Archive preserves the CIA's World Factbook and its predecessors in one searchable research database. Release v4.0 extends the archive from 36 editions (1990 to 2025) to **63 editions across 55 years (1971 to 2025)**. It adds 27 printed issues that had not been available as structured data: the *Basic Intelligence Factbook* (1971 to 1974, distributed inside government at the time), the *National Basic Intelligence Factbook* (1975 to 1980) and the printed *World Factbook* (1981 to 1989). The online Factbook ended on 4 February 2026.

| | v3.5 (March 2026) | v4.0 |
|:--|--:|--:|
| Years covered | 1990-2025 (36) | 1971-2025 (55) |
| Editions | 36 | 63 (27 print, 36 digital) |
| Entities | 281 | 294 |
| Edition entries | 9,536 | 14,692 |
| Text fields | 1,071,603 | 1,302,004 |
| Structured values | 1,775,588 | 1,859,837 |

This release covers **parsed text fields and the values derived from them**, which is what the 1990-2025 releases covered. Page scans, maps, flags and photographs are not part of it. Images for 1971-2025 are planned as a later, separate addition.

## How the archive was made

| Editions | Published input | Treatment |
|:--|:--|:--|
| 1971-1974 | Released scans of the semiannual *Basic Intelligence Factbook* (7 issues) | OCR, entry and field parsing, review against the page images |
| 1975-1980 | Scans of the *National Basic Intelligence Factbook* (11 issues) | Same |
| 1981-1989 | Scans of the printed *World Factbook* (9 issues) | Same |
| 1990-1999 and 2001 | Project Gutenberg plain-text editions | Year-specific text parsers |
| 2000 and 2002-2020 | CIA HTML archives preserved by the Wayback Machine | Parsers for successive HTML layouts |
| 2021-2025 | Snapshots of the community `factbook.json` mirror | Year-end snapshots; 2025 uses the last one before shutdown |

Each printed issue was read by OCR, split into country entries and fields, and corrected in several review rounds against the page images. Every print field records the scan it came from and its page number, so a value can be checked against the printed page. Print captions are linked to modern field names where an equivalent exists. Years with two issues (1971 and 1973 to 1979) keep one main issue per year, with the other issue stored alongside it.

## What was verified

**Print years.** The project maintained two copies of the 1971-1989 text, one behind the website and one inside the offline app, and compared them field by field before release. Where they differed, v4.0 uses the text that had been checked against the scans. Proposed corrections that were not individually confirmed against a scan were left out, as were duplicate copies of 18 entries. Numbers used for structured values were range-checked and compared with neighbouring editions, and doubtful ones remain as text only.

**Digital years.** The 1990-2025 text was compared field by field with v3.5. It is identical except for one repaired entry: in the 1998 edition, the appendix "Notes and Definitions" had been parsed into the Zimbabwe entry, and those 176 rows are removed. Thirty-eight entries are re-linked to the correct entity, and 13 entities are added. The earlier validation of the digital years against the published raw sources (99.93% matching rows, May 2026) is described in the October 2026 report and was not rerun for this release.

**File integrity.** The release file passes SQLite's integrity check and the repository's own integrity script, which reports the same five known findings for 1990-2025 as it does for v3.5.

## Ways to use it

The database is a single SQLite file with the same main tables as v3.5, so existing SQL and Python queries continue to run. New tables describe editions, print sources and withheld entries. One change needs attention: **35,708 structured values are rescaled**. Figures printed as "2.5 million" were stored as 2.5 in v3.5 and are stored as 2,500,000 in v4.0. The release notes list the affected fields.

The [website](https://worldfactbookarchive.org/) offers browsing, search, comparison and export for the same years, and the [offline app](https://worldfactbookarchive.org/apps) bundles the 1971-2025 Factbook for use without a connection. The database, checksums and an optional research database with field-level provenance for the print years are on [GitHub Releases](https://github.com/MilkMp/CIA-World-Factbooks-Archive-1971-2025/releases). Cite the project's concept DOI, [10.5281/zenodo.18884612](https://doi.org/10.5281/zenodo.18884612), when referring to the continuing archive.

## Limits that matter for research

Factbook entries are the CIA's dated assessments, not measurements made by this archive. For the print years in particular:

- **OCR.** Print text can still contain misread characters. Check the page reference before making a precise historical claim.
- **Withheld entries.** 58 entries in the 1971-1974 issues were removed from the released scans. They are listed with their release note and have no fields.
- **Missing issue.** The January 1972 issue has not been located.
- **Units.** The 1975-1978 issues print miles and square miles. Structured values are converted and flagged as computed; the text keeps the printed figure.
- **Differences from the website and app.** Until both are rebuilt from this release, a small share of print fields can read differently there.

No claim of exhaustive, error-free transcription is made. The October 2026 executive summary and full report, which document the 1990-2025 methods in detail, are kept in the repository's [archive folder](https://github.com/MilkMp/CIA-World-Factbooks-Archive-1971-2025/tree/main/archive/1990-2025-v3.5).

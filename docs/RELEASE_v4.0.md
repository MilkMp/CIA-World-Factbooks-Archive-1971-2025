# v4.0 -- The archive now starts in 1971

## Summary

- Coverage grows from 1990-2025 to **1971-2025**: 55 years, 63 editions.
- Adds 27 print issues that were never published as data before:
  - *Basic Intelligence Factbook*, 1971-1974 (7 semiannual issues, government-only at the time; January 1972 has not been found)
  - *National Basic Intelligence Factbook*, 1975-1980 (11 issues)
  - *The World Factbook*, 1981-1989 (9 annual editions)
- The 1990-2025 text is unchanged from v3.5 apart from one repaired entry (Zimbabwe 1998); see "Changes to 1990-2025".
- Existing v3.5 queries keep working: the original tables keep their names and columns. New tables describe editions, print sources and withheld entries. One thing to check: 35,708 structured values that were stored without their "million" or "billion" multiplier are now stored in full (see below).

## What changed

| Scope | v3.5 | v4.0 |
|-------|------|------|
| Years covered | 1990-2025 (36) | 1971-2025 (55) |
| Editions | 36 | 63 (27 print issues + 36 digital) |
| Entities | 281 | 294 |
| Edition entries | 9,536 | 14,692 (13,218 in each year's main issue) |
| Data fields | 1,071,603 | 1,302,004 |
| ... of which 1971-1974 | 0 | 49,060 |
| ... of which 1975-1989 | 0 | 181,519 |
| Structured sub-values | 1,775,588 | 1,859,837 (74,714 from print years) |
| Database size | ~662 MB | ~753 MB (262 MB compressed) |

**Text only.** Like the 1990-2025 releases, v4.0 holds parsed text fields and structured values. It contains no scans, maps, flags or photographs. Images for 1971-2025 are planned as a later, separate addition.

## How the print years were made

The 1971-1989 editions exist only as scanned books. Each issue was read by OCR, split into entries and fields, and checked in several review rounds against the page images. Every print field carries the scan it came from and its page number (`PrintFieldSources.SourceID`, `PDFPage`), so any value can be checked against the printed page. Scans are not part of this release; the source list links to the CIA Reading Room (CREST), the Internet Archive and HathiTrust copies. See [METHODOLOGY.md](METHODOLOGY.md#9-the-1971-1989-print-issues-v40).
## Things to know before you use the print years

- **Two issues in some years.** 1971 and 1973-1979 have two issues each. `Countries` holds one main issue per year (December 1971; July for 1973-1979), and the other issue is in `AltCountries`. The view `AllCountries` gives both. Queries on `Countries` therefore still return one entry per country per year.
- **Withheld entries.** 58 entries in the 1971-1974 issues were removed from the released scans. They appear in `WithheldEntries` with the release note and page reference, and have no fields.
- **Missing issue.** January 1972 has not been located.
- **OCR.** Print text can still contain misread characters. Numbers used for structured values were range-checked and compared with neighbouring editions; doubtful ones were left as text only.
- **Units.** 1975-1978 issues print miles and square miles. Structured values are converted to km and sq km and flagged `IsComputed = 1`; the text keeps the printed figure.
- **Field names.** Print captions differ from modern ones (for example "Legal name", "Shortages"). `FieldNameMappings` links them to canonical names where one exists.

## Changes to 1990-2025

Compared field by field with the v3.5 `factbook.db` (27 Dec 2026):

| Change | Count | Detail |
|--------|-------|--------|
| Fields removed | 176 | All in Zimbabwe 1998: the edition's "Notes and Definitions" appendix had been parsed into the last country entry |
| Fields changed | 1 | Zimbabwe 1998 "Illicit drugs", appendix text trimmed off the end |
| Fields added | 0 | Every other 1990-2025 field is byte-for-byte the same |
| Entries re-linked to the right entity | 38 | For example Soviet Union, German Democratic Republic, Cape Verde and Isle of Man in 1990-1991 were attached to the wrong `MasterCountryID` |
| Entities added | 13 | Four dissolved states that had no record of their own (Soviet Union, German Democratic Republic, South Yemen, Iraq-Saudi Arabia Neutral Zone) and nine that exist only in the print years |
| Entity types corrected | 4 | Georgia and Zimbabwe are sovereign; Cook Islands and Niue are freely associated |
| Structured values rescaled | 35,708 | **Breaking for some queries.** Figures printed as "2.5 million" or "3.86 billion kWh" were stored as 2.5 and 3.86 in v3.5. They are now stored in full (2,500,000 and 3,860,000,000). Affects labor force, electricity, natural gas and urban-area values |
| Structured values added | 9,797 | Mostly military manpower, 1990-1996 land use, and early area and GDP figures |
| Structured values removed | 262 | Values that belonged to the removed appendix rows |

The repository's integrity script gives the same five known findings for 1990-2025 as it does for v3.5 (for example the 2006, 2007 and 2012 redirect pages). Duplicate entry names drop from 5 to 3. For the print years it reports about 280 empty fields out of 230,000 and flags 1987-1989 for fast growth, which reflects the editions themselves getting longer.

## Download

| File | Who it is for | Size |
|------|---------------|------|
| **`factbook.db.gz`** | **The download most people need.** The complete 1971-2025 Factbook in one SQLite file | 262 MB (753 MB unpacked) |
| `factbook-research-v4.0.sqlite` | Optional extra. How the 1971-1989 print issues were read and corrected; not a second copy of the Factbook | 252 MB |
| `SHA256SUMS.txt` | Checksums for both | 1 KB |

**About the research file.** Optional research database for the 1971-1989 print issues (252 MB, one file). It holds text and records only: 240,498 print fields as the website shows them, how each was read from the page (source document, page, printed caption, column and line, review status), 114,004 reviewed corrections with reasons, and the list of public source documents. No scans, images or page text. A small share of its field text differs from `factbook.db`, which also carries later checked fixes.

```sh
sha256sum -c --ignore-missing SHA256SUMS.txt
gunzip factbook.db.gz
```

## Cite

Milkovich, M. (2026). *CIA World Factbook Archive 1971-2025* (Version 4.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18884612
## Licence

Code in this repository is released under the MIT licence. The database is dedicated to the public domain under CC0 1.0. The World Factbook itself is a work of the United States Government and is in the public domain (17 U.S.C. § 105).

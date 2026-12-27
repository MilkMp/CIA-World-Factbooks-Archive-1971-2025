# Database Schema

## Overview

Version 4.0 covers 1971-2025 in one SQLite file, `factbook.db`. The six core tables are the same as in v3.5, so queries written for 1990-2025 still run. Three columns were added to `Countries`, and seven tables and one view were added for the 1971-1989 print issues. They are described under [Added in v4.0](#added-in-v40-1971-1989-print-issues). Column types below are shown as in the original SQL Server build; in the SQLite file they are INTEGER, TEXT and REAL.

## Entity-Relationship Diagram

```
MasterCountries (294 rows)
  |
  |-- 1:N --> Countries (13,251 rows: one per entity per year, main issue)
  |             |
  |             |-- 1:N --> CountryCategories (115,460 rows)
  |             |             |
  |             |             |-- 1:N --> CountryFields (1,302,004 rows)
  |             |                           |
  |             |                           |-- 1:N --> FieldValues (1,859,837 rows)
  |             |                           |-- 1:1 --> PrintFieldSources (230,579 rows, 1971-1989 only)
  |             |
  |             |-- N:1 --> Editions (63 rows) via EditionKey
  |
  |-- 1:N --> AltCountries (1,499 rows: second issue of a year)
  |-- self-ref (AdministeringMasterCountryID)

FieldNameMappings (3,118 rows) -- standalone lookup, joins on FieldName
WithheldEntries (58 rows)      -- entries cut from the released 1971-1974 scans
```

## Tables

### 1. MasterCountries

One row per canonical entity across all years. Provides stable identity for cross-year queries.

| Column | Type | Description |
|--------|------|-------------|
| MasterCountryID | INT IDENTITY | Primary key |
| CanonicalCode | NVARCHAR(10) | FIPS 10-4 code (e.g. "US", "CH") |
| CanonicalName | NVARCHAR(200) | Canonical name (e.g. "United States") |
| CreatedDate | DATETIME | Row creation timestamp |
| ISOAlpha2 | NVARCHAR(2) | ISO 3166-1 alpha-2 code (e.g. "US", "CN") |
| EntityType | NVARCHAR(20) | Classification: sovereign, territory, disputed, etc. |
| AdministeringMasterCountryID | INT | FK to self: which sovereign administers this territory |

**Indexes:** Unique on CanonicalCode.

### 2. Countries

One row per entity per year. Links to MasterCountries for cross-year identity.

| Column | Type | Description |
|--------|------|-------------|
| CountryID | INT IDENTITY | Primary key |
| Year | INT | Factbook edition year (1971-2025) |
| Code | NVARCHAR(10) | FIPS code as it appeared in that year's data |
| Name | NVARCHAR(200) | Country name as it appeared in that year |
| Source | NVARCHAR(50) | Data source: "pdf" (print issue read from a scan), "text", "html", "json", or "withheld" (placeholder, no fields) |
| MasterCountryID | INT | FK to MasterCountries |
| EditionKey | TEXT | FK to Editions, for example `1975-07` or `1990` (new in v4.0) |
| PrintedName | TEXT | Name as printed in a 1971-1989 issue (new in v4.0) |
| SourceKey | TEXT | Stable key of the entry in the print source (new in v4.0) |

**Indexes:** Year, Code.

For years with two print issues (1971, 1973-1979), `Countries` holds the main issue only, so there is still one row per entity per year. The other issue is in `AltCountries`; the `AllCountries` view gives both.

### 3. CountryCategories

Section headings within each country-year (e.g. "Geography", "Economy", "People and Society").

| Column | Type | Description |
|--------|------|-------------|
| CategoryID | INT IDENTITY | Primary key |
| CountryID | INT | FK to Countries |
| CategoryTitle | NVARCHAR(200) | Section heading |

**Indexes:** CountryID.

### 4. CountryFields

Individual data fields. This is the main data table (~1M rows, ~263 MB of content).

| Column | Type | Description |
|--------|------|-------------|
| FieldID | INT IDENTITY | Primary key |
| CategoryID | INT | FK to CountryCategories |
| CountryID | INT | FK to Countries |
| FieldName | NVARCHAR(200) | Field name as it appeared in source data |
| Content | NVARCHAR(MAX) | The actual data value (text) |

**Indexes:** CategoryID, CountryID.

### 5. FieldNameMappings

Maps the distinct field name variants to canonical names. Join on `CountryFields.FieldName = FieldNameMappings.OriginalName`.

**Coverage guarantee:** Every distinct `CountryFields.FieldName` value must have a corresponding row in `FieldNameMappings`. The export pipeline verifies this and auto-backfills any gaps (typically case variants from SQL Server's case-insensitive collation vs SQLite's case-sensitive matching).

| Column | Type | Description |
|--------|------|-------------|
| MappingID | INT IDENTITY | Primary key |
| OriginalName | NVARCHAR(200) | Raw field name as found in CountryFields |
| CanonicalName | NVARCHAR(200) | Standardized field name |
| MappingType | NVARCHAR(30) | How it was classified: identity, rename, dash_format, consolidation, country_specific, noise, unmapped |
| ConsolidatedTo | NVARCHAR(200) | Parent field for sub-field consolidation (e.g. "Petroleum" for oil sub-fields) |
| IsNoise | BIT | 1 = parser artifact/fragment, should be excluded from analysis |
| FirstYear | INT | Earliest year this field name appears |
| LastYear | INT | Latest year this field name appears |
| UseCount | INT | Total occurrences across all country-years |
| Notes | NVARCHAR(500) | Optional notes about the mapping |

**Indexes:** CanonicalName, Unique on OriginalName.

### 6. FieldValues

Structured sub-values parsed from `CountryFields.Content`. Each CountryFields row may produce 1-N FieldValues rows. Stored in `factbook.db` (consolidated since v3.2).

| Column | Type | Description |
|--------|------|-------------|
| ValueID | INT IDENTITY | Primary key |
| FieldID | INT | FK to CountryFields.FieldID |
| SubField | TEXT | Sub-field label: 'total', 'male', 'female', 'land', 'value', etc. |
| NumericVal | REAL | Parsed numeric value (NULL if non-numeric) |
| Units | TEXT | Unit string: 'sq km', '%', 'years', 'USD', 'bbl/day', etc. |
| TextVal | TEXT | Non-numeric content (country names, descriptions) |
| DateEst | TEXT | Estimation date: '2024 est.', 'FY93' |
| Rank | INT | Global rank if present in source text |
| SourceFragment | TEXT | Exact substring of Content that produced this row |
| IsComputed | INTEGER | 1 = value was derived by computation (e.g. averaging male/female), not directly present in source text |

**Indexes:** FieldID, SubField, NumericVal (WHERE NOT NULL).

**IsComputed flag:** Most values are extracted directly from `CountryFields.Content` (`IsComputed = 0`). A small number of values are computed from neighboring sub-values when the source text does not include them explicitly (e.g. total life expectancy averaged from male and female values in pre-1995 data). These are flagged with `IsComputed = 1` so consumers can distinguish extracted values from derived ones.

## Added in v4.0 (1971-1989 print issues)

### 7. Editions

One row per edition: 27 print issues (1971-1989) and 36 digital editions (1990-2025).

| Column | Type | Description |
|--------|------|-------------|
| EditionKey | TEXT | Primary key: `YYYY-MM` for print issues, `YYYY` for digital editions |
| Year, IssueMonth | INTEGER | Edition year; month for print issues |
| Kind | TEXT | `print` or `digital` |
| Title | TEXT | Title of the publication at the time, for example "National Basic Intelligence Factbook" |
| Label | TEXT | Display label, for example "July 1975" |
| IsPrimary | INTEGER | 1 for the main issue of the year (the one in `Countries`) |
| SortOrder | INTEGER | Chronological order, 1-63 |
| Distribution | TEXT | `government` for the seven 1971-1974 issues, which were not sold to the public |
| SourceNote | TEXT | Where the scan came from and what was withheld |

### 8. AltCountries and the AllCountries view

`AltCountries` (1,499 rows) has the same columns as `Countries` plus `AltReason`. It holds the entries of the second issue of a year (`second_issue`, 1,494 rows) and five entries that repeat an identity within one issue (`repeated_identity`). Their fields are in `CountryFields` under the same `CountryID`.

`AllCountries` is a view over both tables (14,750 rows) with `IsPrimary` and `AltReason`. Use it when you want every issue; use `Countries` when you want one entry per entity per year.

### 9. PrintFieldSources

One row for each 1971-1989 field (230,579 rows): where it was read from.

| Column | Type | Description |
|--------|------|-------------|
| FieldID | INTEGER | FK to CountryFields |
| FieldKey | TEXT | Stable key of the field in the print source |
| SourceID | TEXT | Identifier of the scan (CIA Reading Room document number or library scan id) |
| PDFPage | INTEGER | Page of the scan the field was read from |
| OriginalCaption | TEXT | Heading as printed |
| ModernTopic | TEXT | Matching modern Factbook topic, where one exists |
| MappingStatus | TEXT | How the printed heading relates to a modern field, for example `modern_equivalent` (194,172), `historical_only` (18,082), `modern_component` (10,270), `needs_review` (5,389) |
| NumericComparable | INTEGER | 1 if the values can be compared with the modern field |

### 10. WithheldEntries

58 entries that the CIA cut from the released 1971-1974 scans (for example Canada, Israel and the United Kingdom). Each row names the issue, the entity, the scan and page where the gap is, how many pages were withheld, and the basis for identifying it. These entries have a placeholder row in `Countries`/`AltCountries` with `Source = 'withheld'` and no fields.

### 11. DatasetInfo, ReleaseBuildLog, ISOCountryCodes

- `DatasetInfo` (Key, Value): version, coverage, licence and build counts.
- `ReleaseBuildLog` (FieldKey, Action, Note): 8,492 print fields where the release build chose between two reviewed versions of the text, with the reason.
- `ISOCountryCodes` (250 rows): ISO 3166-1 alpha-2, alpha-3 and numeric codes with names.

### 12. CountryFieldsFTS

FTS5 full-text index over `CountryFields.Content` (1,302,004 rows). See the [SQLite FTS5 documentation](https://www.sqlite.org/fts5.html) for query syntax.

## Key Relationships

- Every `Countries` row should link to a `MasterCountries` row via `MasterCountryID` (some historical entities may be NULL)
- Every `CountryCategories` row belongs to exactly one `Countries` row
- Every `CountryFields` row belongs to both a `CountryCategories` row and a `Countries` row
- Every `CountryFields.FieldName` must have a corresponding `FieldNameMappings.OriginalName` entry
- `FieldNameMappings` is a standalone lookup table joined by field name string matching
- Every `FieldValues` row belongs to exactly one `CountryFields` row via `FieldID`

## Cross-Year Querying Pattern

To query a field across years with consistent naming:

```sql
SELECT c.Year, mc.CanonicalName AS Country, cf.Content
FROM CountryFields cf
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c ON cf.CountryID = c.CountryID
JOIN MasterCountries mc ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Population'
  AND mc.CanonicalName = 'United States'
  AND fm.IsNoise = 0
ORDER BY c.Year;
```

# CIA World Factbook Archive 1971-2025

A complete, structured archive of the CIA World Factbook spanning **55 years** (1971-2025, 63 editions), covering **294 entities** with **1.3 million data fields** in a normalized SQLite database.

The CIA World Factbook was discontinued on **February 4, 2026**. This archive preserves the 36 digital editions published since 1990 and 27 print issues from 1971-1989, read from released scans, in a structured, queryable format.

An interactive web application for exploring this archive is available at **[worldfactbookarchive.org](https://worldfactbookarchive.org/)**. The website queries the database to let users browse countries, compare fields across years, view rankings, track historical trends, and perform full-text search across all 36 editions.

---

## At a Glance

| Metric | Value |
|--------|-------|
| **Years covered** | 1971-2025 (63 editions: 27 print issues, 36 digital) |
| **Entities** | 294 |
| **Edition entries** | 14,692 |
| **Data fields** | 1,302,004 |
| **Structured sub-values** | 1,859,837 (parsed from raw text) |
| **Field name variants** | 3,118 mapped to 2,143 canonical names |
| **Database size** | ~753 MB (SQLite with FTS5 index) |
| **License** | MIT (code) / CC0 1.0 (data) |
| **DOI** | [10.5281/zenodo.18884612](https://doi.org/10.5281/zenodo.18884612) |

---

## Wiki Pages

- **[Database Schema](Database-Schema)** -- Tables, columns, relationships, and how to query the SQLite file
- **[Data Sources & Formats](Data-Sources-and-Formats)** -- Where the data came from and the 7+ format variants across the digital years
- **[Field Name Mappings](Field-Name-Mappings)** -- How field name variants normalize to canonical names
- **[ETL Pipeline](ETL-Pipeline)** -- How raw Factbook editions were parsed and loaded
- **[Entity Coverage](Entity-Coverage)** -- 294 entities, dissolved states, entity types, and year-by-year coverage
- **[Structured Sub-Values (FieldValues)](Structured-Sub-Values)** -- Machine-readable numeric values parsed from raw text blobs
- **[Query Examples](Query-Examples)** -- Ready-to-use SQL queries for common analysis tasks
- **[Known Quirks & Limitations](Known-Quirks)** -- Format edge cases, data gaps, and encoding issues

---

## Data Integrity

No Factbook content is added or altered. The parsing process structures the CIA's raw text into queryable fields -- removing formatting artifacts, sectioning headers, and deduplicating noise lines -- but the actual data values are exactly as the CIA published them.

The only additions are reference lookup tables (FIPS-to-ISO code mappings, entity classifications, COCOM regional assignments) that sit alongside the original data, not inside it. In the FieldValues table, a small number of rows are derived by computation (e.g. total life expectancy averaged from male/female in pre-1995 data); these are flagged with `IsComputed = 1`.

---

## Citation

> Milkovich, M. (2026). *CIA World Factbook Archive 1971-2025* (Version 4.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18884612

# Sample run report

*Illustrative. The companies and figures below are invented to show the format.*

## A healthy run

```
Job scan complete — 2026-12-01    duration: 412s    scoring: v4

New postings added: 6
  Green  (apply now):   1
  Yellow (this week):   3
  Blue   (monitor):     2
  Red    (skip):        0

Coverage:
  LinkedIn:        14 discovery → 11 shortlisted → 10 resolved → 10 details → 4 rows
  WTTJ:            3 found → 1 row
  Indeed.fr:       2 found → 0 rows (both stale)
  HelloWork:       1 found → 1 row
  Cadremploi:      0 found
  France Travail:  2 found → 0 rows (both stale)

Skipped:
  Already in sheet (company+title):              19
  Already in sheet (LinkedIn ID, before fetch):   2
  Staleness >60 days:                             5
  Salary below floor:                             0
  Employment anchored outside FR:                 3
  Seniority / role tier:                          4
  Weak-language gate:                             2
  Other language gate:                            1
  Description not loaded:                         0

Top 3 by score:
  1. 86 | Northwind Travel — Account Executive Iberia | blocked: 3 days/month Paris | LinkedIn
  2. 74 | Contoso Hotels — Guest Experience Manager | local, on-site | WTTJ
  3. 71 | Fabrikam Software — SDR (EN/ES) | remote, entity unstated (−3) | LinkedIn

Build an application for any of these?
```

## A degraded run

```
⚠️  LINKEDIN_EXTRACTION_DEGRADED
  discovery_queries_ok   13 / 14
  shortlist_size         12
  resolution_ok          2 / 8
  details_fetched        2
  linkedin_timeouts      1
  → Triggered: resolution_ok < 0.6 × attempts; details_fetched < 0.5 × shortlist_size
  → This scan's LinkedIn coverage is NOT trustworthy. Rows written are real, but treat
    a job's absence from the sheet as UNKNOWN, not as "not posted".

Unresolved strong leads:
  - Northwind Travel — Account Executive Iberia — 3 days ago — Paris (hybrid)
  - Litware — Business Developer EN/ES — 6 days ago — remote EU
  ...
```

# Sheet schema

## Results tab: columns A–R

| Col | Header | Value |
|---|---|---|
| A | discovered_date | YYYY-MM-DD |
| B | STATUS | `NEW`. Lifecycle: NEW → APPLIED, REJECT, DUPLICATE, EXPIRED or PACK_RDY |
| C | source | LinkedIn, WTTJ, Indeed.fr, HelloWork, Cadremploi, France Travail |
| D | source_url | full direct URL |
| E | company | or `Not disclosed` |
| F | role_title | exact title, with the company name stripped |
| G | track | one of the profile's tracks |
| H | location | city or region as listed |
| I | work_type | Remote, Hybrid or On-site |
| J | contract_type | CDI, CDD, LIB, MIS, CCE, SAI or FRA |
| K | contract_flag | Standard or Penalized |
| L | salary_stated | salary text or `Not stated` |
| M | language_boost | YES or NO |
| N | language_detail | `tier:`, matched language phrase, cadence figure, `domain-gap:` and growth flags |
| O | score | integer 0–100, after modifiers |
| P | score_color | Green, Yellow, Blue or Red |
| Q | duplicate_flag | `NO` or `YES — also on <source>` |
| R | scoring_version | `v4` |

Rows written before a scoring change don't carry a version. Never compare their scores with a v4 row.

### Colours

Set up conditional formatting once on column P, as four `TEXT_EQ` rules:

| Value | Fill |
|---|---|
| Green | `#D5F5E3` |
| Yellow | `#FEF9E7` |
| Blue | `#D6EAF8` |
| Red | `#FADBD8` |

Rows land correctly whether or not the rules exist. Without them, the rows simply aren't coloured.

## Telemetry tab: columns A–L

`run_date | run_mode | duration_s | linkedin_queries | linkedin_ids_returned | linkedin_dedup_dropped | linkedin_details_fetched | web_sources_fired | web_fetches | rows_written | rows_skipped_dedup | rows_skipped_filter`

- `run_mode`: `scheduled-v4` or `manual-v4`
- `linkedin_ids_returned`: confirmed matching IDs. This is the alarm's primary input.
- `web_sources_fired`: a comma-separated list of the web sources that returned results. Empty is a red flag.
- `duration_s`: integer seconds, or `-1` if unknown. Never a string.

Don't silently re-point a field. If a column's meaning changes, add a changelog entry, because historical rows get compared against new ones.

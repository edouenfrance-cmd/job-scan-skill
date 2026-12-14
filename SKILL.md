---
name: job-scan
description: Scans French and EU job boards (LinkedIn, Welcome to the Jungle, Indeed.fr, HelloWork, Cadremploi, France Travail, plus EU-remote roles) for the candidate described in config/profile.yaml. It rejects structurally impossible postings, scores the rest 0-100 on the shared v4 rubric in references/scoring.md, deduplicates against the sheet, and appends new rows plus one telemetry row to Google Sheets. Use when the user says "run the job scan", "scan for new jobs", "any new jobs?", "check the boards" or similar.
---

# Job scan, v4

One run produces a small set of fresh, scored, deduplicated postings in the results tab and one telemetry row in the telemetry tab.

**Read `config/profile.yaml` first.** It holds the sheet ID, the candidate profile, salary bands, commute reach and search budgets. Don't ask the user for anything it contains.

**Scoring lives in `references/scoring.md`.** It is the single source of truth, shared with any other skill that writes to the same tab. Step 3 and Step 4 summarize it. If they ever disagree, the file wins.

---

## Step 0: Load tools in one batch

Load the Google Sheets tools (`get_values`, `append_values`, `update_values`, `update_spreadsheet`, `get_spreadsheet`), the LinkedIn tools (`search_jobs`, `get_job_details`), web fetch and web search in **one** tool-search call. Connector prefixes vary by surface. If an exact-name select misses, run one keyword search and say in the report which prefix resolved.

### Call budget: 3 Sheets calls per healthy run

| Step | Call | Note |
|---|---|---|
| 1 | `get_values` on the dedup columns | the only read in the run |
| 6 | `append_values` on the results tab | all new rows in one batch |
| 8 | `append_values` on the telemetry tab | one row |

Nothing else belongs on the hot path. No table lookups: `append_values` finds the last row itself. No per-run colouring: conditional formatting does that. No re-read to verify: the append response returns the range it wrote.

## Step 0b: Sync any CSV left by a failed run

If an earlier run couldn't reach the sheet, its rows are in `outputs/job_scan_<date>.csv`. Once Step 1's read succeeds, which proves the connector is up, load those files in date order, drop rows already in the dedup index, and **bundle the survivors into Step 6's append**, so they cost no extra call. When that succeeds, rename each file to `.synced`. Keep them as an audit trail; never delete them.

## Step 1: Build the dedup index (1 call)

Read only the `source_url`, `company` and `role_title` columns (D:F). Reading the full width of a large tab can exhaust the context budget before the search starts. **Don't re-read later in the run.**

Build three sets:

1. **URL set**: checked at write time.
2. **LinkedIn ID set**: the numeric ID from every LinkedIn URL. It's checked the moment an ID resolves, before paying for job details.
3. **Company + title set**: lowercase, whitespace collapsed, `(H/F)`, `(F/H)`, `(m/f/d)` and trailing punctuation stripped. It's checked on **listing text**, so a job that's already logged costs no resolution work. LinkedIn re-posts the same role under new IDs, so expect this to be the highest-volume gate.

If the tab has no header, write the one in `references/sheet-schema.md` first.

## Step 2: Budgeted search

| Source | Budget (from profile) | Under pressure |
|---|---|---|
| Web search | 12 queries | **never cut** |
| LinkedIn discovery | 14 queries, 1 page each, **serialized** | cut to 8 first |
| LinkedIn ID resolution | 24 card clicks, **serialized** | cut to 12 |
| `get_job_details` | 24, resolved IDs only | cut to 12 |
| `web_fetch` | 12, URLs not already in the sheet | cut to 6 |

**Run them in this order:**

1. **All web queries in parallel, first.** They use a different backend with no shared state, so this is safe. Running them first guarantees they happen even under later budget pressure. Silently skipped web lanes have been the single biggest source of false negatives.
2. **LinkedIn discovery, one query at a time.** A browser-automation server is not an API: parallel calls wedge the shared browser profile. If a query times out, retry it once, serially. If it fails twice, log it as `errored`. Never skip it silently.
3. **LinkedIn ID resolution**, serialized (2C below).
4. **Web fetches**, in blocks of about 5.

Expect the web lane to return many expired postings. The staleness rule catches them, so don't spend fetches arguing with an obviously dead one.

### 2A: Discovery queries

Build them from the profile's tracks, `base_city` and edge languages. Append `NOT Senior NOT Lead NOT Director NOT Head NOT Principal`. Use the patterns below.

- Track × base city: `business developer commercial B2B {city}`, `account executive {city}`
- Track × edge languages × country: `account executive bilingue anglais espagnol France` (remote, hybrid)
- Track × the country's hub cities: `business developer bilingue Paris OR Lyon` (hybrid)
- EU-wide in the edge languages: `account executive Spanish English remote Europe`, `"employer of record" OR EOR remote Europe`

> Never filter by a country where the candidate can't be employed. That query can only return rejects. Serving a *market* from the authorised country is fine. Requiring *residence* in another country is not.

### 2B: Web queries

Use `site:` queries against Welcome to the Jungle, HelloWork, France Travail, Indeed.fr and Cadremploi for each track in the base city and nationally. Add EU-remote queries for the edge languages, and one query that targets blocked-cadence roles directly: `"one week per month" OR "quarterly onsite" OR "monthly travel" remote Europe`.

### 2C: Parse the text, filter for free, then resolve IDs

`search_jobs` returns a rich text block and **no** job IDs. Do the whole triage on the text, and only spend calls on IDs for candidates that survive it.

**Stage 1: parse.** From each card, take the title, company, location, work type, salary if shown, and posted age. Ignore the UI furniture: "Promoted", "Easy Apply", "Viewed", alumni counts, pagination. Cards after a "we found more results" separator are fuzzy matches: keep them, but rank them lower. **Fewer than 5 parsed cards means the page changed shape. Raise the alarm in Step 7.**

**Stage 2: free filters.** Drop a card when the text alone is decisive: the company-and-title dedup, a seniority word, an excluded role family (internships, apprenticeships, call centre, independent agent), a stated salary below the floor, or an age past the staleness limit. **Don't** drop a card for its city: under the cadence rule a distant posting can still score well. Rank the survivors by edge-language signal, then local mention, then track keywords, then recency. Take the top N, where N is the resolution budget.

**Stage 3: resolve IDs by clicking.** LinkedIn writes the job ID into the URL when a card is opened:

1. Open the discovery search URL in a browser pane signed in to the candidate's session.
2. Use `find` to locate the card by its exact printed title.
3. Click it. The URL becomes `…?currentJobId=<ID>…`.
4. The page title becomes `<title> | <company> | LinkedIn`, which **confirms the match**. If it doesn't match, resolution failed: don't guess, and don't write a row.

Then check the ID against dedup set 2, call `get_job_details`, and store `https://www.linkedin.com/jobs/view/<ID>/`.

Don't try to scrape IDs from the DOM. There are none on unselected cards: no hrefs, no data attributes, nothing in the embedded JSON. A standalone job page doesn't render its description in an automated pane, so `get_job_details` is the only route to it. If that call reports that the browser profile didn't shut down cleanly, the server is wedged and only a restart fixes it. Say so, list the unresolved leads by name, and stop fetching LinkedIn details.

Zero new candidates is a valid outcome. Write zero rows and say so.

## Step 3: Hard rejects

Apply the reject list in `references/scoring.md`, cheapest first: duplicate URL, missing description, staleness, salary floor, employment anchored outside the authorised countries, track, role tier, seniority, experience and degree, the weak-language gate, languages the candidate doesn't speak, and the contract flag.

Write the role tier into `language_detail` with a `tier:` prefix, so it's visible without re-reading the description.

## Step 4: Score

Score 0–100 with the components, cadence ladder and modifiers in `references/scoring.md`, then assign the colour. Record the matched language phrase, the cadence figure, any `domain-gap:` and any growth signals in `language_detail`. Growth signals are flagged, never scored.

## Step 5: Duplicates across sources

Within this run's batch only: if the same company and title come from more than one source, set `duplicate_flag` to `YES — also on <source>` on each. Don't touch rows already in the sheet.

## Step 6: Write rows (1 call)

Sort by colour (Green, Yellow, Blue, Red), then by score descending. Append every row in **one** `append_values` call anchored at `A1`. Google finds the last row itself and doesn't overwrite the header. Keep the first row number from the response for the report.

Never write a row with company, title or location blank. That means the description wasn't parsed, and Step 3 should have caught it.

### Fallback ladder

Classify the error before you retry. **Connection** failures (timeout, disconnect, 5xx) get backoff of 10s, then 20s, for at most 3 attempts. **Semantic** failures (bad range, tab not found) and **auth** failures (401, 403) get no retry.

- **A: semantic error.** Compute the exact range from the existing row count and write it with `update_values`. Re-read just that range and confirm the URLs match. On a mismatch, a concurrent writer got there first: re-read, recompute and rewrite the missing rows.
- **401 or 403:** the user needs to re-authorize. Go to B and tell them.
- **B: connector down.** Write `outputs/job_scan_<date>.csv` with the sheet header. Set the run status to `MCP_DOWN_LOCAL_FALLBACK` and put it at the top of the report. Step 0b syncs it automatically on the next healthy run.

## Step 7: Report

**Degradation alarm.** Compute these metrics:

| Metric | Meaning |
|---|---|
| `discovery_queries_ok` | discovery queries that returned ≥ 5 parsed cards |
| `shortlist_size` | candidates that survived Stage 2 |
| `resolution_ok / attempts` | clicks confirmed by the page title |
| `details_fetched` | successful `get_job_details` calls |
| `linkedin_timeouts` | timeouts, including retries |

Raise the alarm if any of these is true:
- `discovery_queries_ok < 0.8 × queries`
- `resolution_ok < 0.6 × attempts`
- `shortlist_size ≥ 5` and `details_fetched < 0.5 × shortlist_size`
- `linkedin_timeouts ≥ 3`

On any hit, print `⚠️ LINKEDIN_EXTRACTION_DEGRADED` **above** the results, with the metrics and the conditions that triggered. State that a job missing from the sheet now means *unknown*, not *not posted*. List the unresolved strong leads by company, title, age and city, so a failure produces an actionable miss rather than a silent one. Never fold the alarm into the summary, and never soften it.

Then print the summary: rows added by colour, coverage per source (discovered → shortlisted → resolved → details → rows), skip counts by reason, and the top 3 by score with their cadence and source. See `examples/sample-report.md`.

Finish by offering to build an application for any of them.

## Step 8: Telemetry (1 call)

**Read the telemetry header live and map your values to the names that come back.** Never append from a field order written in a skill file, including this one. The expected columns are in `references/sheet-schema.md`. If the header has changed, say so in the report rather than write a shifted row.

If the connector is down, write `outputs/job_scan_runs_<date>.csv`. Losing telemetry is a data-quality problem. It must never block delivery of the scan results.

## Concurrent runs

`append_values` resolves "last row + 1" on the server at write time, so two concurrent scans never overwrite each other. Both can still decide to add the same job. The worst case is a duplicate row, never lost data.

# Lessons learned

Every rule in `SKILL.md` that looks oddly specific exists because something went wrong without it. Here are the rules, with what went wrong.

## Version history

### v4 (30 Nov 2026): shared scoring, cadence-based geography

1. **One formula across both skills.** The scanner and the single-URL `job-add` skill used different weights (location 25 vs 20, language 15 vs 25) and different Green thresholds (82 vs 75). The same posting scored differently depending on which skill saw it, and nothing in the sheet recorded which one had. Both now derive from `references/scoring.md`, and every row carries `scoring_version`.
2. **Language weight rose from 15 to 25.** A native command of two languages is the scarcest edge in this profile. A posting that genuinely requires both should outrank one that requires neither by far more than it used to. Detection was tightened at the same time: "English a plus" now scores zero.
3. **Geography stopped measuring distance.** The old rule asked where the office was and rejected anything on-site outside a hand-written list of towns. The real questions are which entity signs the contract and whether on-site days come in blocks. A well-paid role with three consecutive days a month in Paris or Barcelona is viable; payroll in another country is not.
4. **Salary weight rose from 15 to 20, and it now buys back distance.** A stated salary above two tiers adds +4 or +8, but only on the distant cadence rungs. An unstated salary buys nothing back.
5. **ID resolution was replaced.** The previous approach (a scoped search to make the target the selected card) confirmed a matching ID on only 2 of 8 attempts. The root cause is below.
6. **Contract weight fell from 15 to 10.** The candidate's circumstances changed and a permanent contract mattered less. When the situation changes, the weights should change with it.

### v3.10: opacity fix

"Salary not stated" used to score above a disclosed low band, so an employer who hid the figure outranked one that disclosed it. Now an unstated salary equals the lowest band.

## Operational lessons

**Don't parallelize a browser-automation MCP server.** The LinkedIn server drives one shared browser profile. Fourteen parallel calls produced 9 timeouts and left the profile reporting that "a previous browser did not shut down cleanly". No retry clears that state; only a server restart does. Serial calls, or three in parallel, produce zero failures. Web search is a different backend and stays fully parallel.

**Read the page as it really is.** LinkedIn puts no job IDs in the search-results DOM except on the one selected card: no hrefs, no `data-job-id`, no URN, nothing in the embedded JSON. An extractor that returned only one ID was faithfully reporting the page, not malfunctioning, and no amount of query tuning would fix it. Clicking the card and reading `currentJobId` from the URL does fix it, and the page title confirms the match.

**Read only the columns you need.** Once the results tab passed 2,500 rows, reading `A:Q` meant about 42,000 cells, which used up the context budget before the search began. Dedup needs `D:F`.

**Verify a header live before appending.** On one run, the telemetry row followed an out-of-date header doc and landed shifted by one column from B onward. That day's data can't be used for comparison. The skill now reads the header and maps by name.

**Never score from a title.** Three rows once went in at 68 with `language_detail = "Description not loaded"`. That's scoring on vibes. A posting with no description is now skipped.

**Staleness needs its own gate.** Recency is worth at most 5 points and bottoms out at 1. Two job-board offers more than a year old were written at Yellow 70. A 60-day cap now rejects them before scoring.

**Expect the web lane to be a graveyard.** On one run, all seven fetched web candidates were expired: one was more than four years old, another ten months. The staleness gate catches them, so don't spend fetches arguing with a dead posting.

**A blind run can look exactly like a healthy one.** On two dates the scan wrote plausible rows while LinkedIn coverage had silently collapsed. The evidence was already in the telemetry; nothing was reading it. The degradation alarm now reads it on every run.

**Some query lore is just superstition.** The `NOT Senior NOT Lead …` chain was suspected of switching LinkedIn into an AI-search mode. The telltale string also appeared on a plain control query, so it's UI boilerplate. The chain does no harm and no measurable good; Step 3 does the real seniority rejection. To test it, change only that one variable.

**Don't filter by a country the candidate can't work in.** A `location: Spain` filter for a candidate who can't be on Spanish payroll could only ever return rejects, and it burned about 20% of the discovery budget on every run. The EU-remote queries already surface roles that serve that market from an eligible country.

**Find the real bottleneck before adding sophistication.** After months of tuning, an audit of the downstream pipeline showed that scanner precision had never been the binding constraint on the outcome; throughput after the scan was. More scanning cleverness would have changed nothing. Measure the constraint first.

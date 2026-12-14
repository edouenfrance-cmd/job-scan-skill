# job-scan-skill

A Claude Agent Skill that scans French and EU job boards on a schedule. It rejects postings that structurally can't work for the candidate, scores the rest from 0 to 100 against a transparent rubric, and appends the new ones to a Google Sheet along with a telemetry row for each run.

I built it for my own job search in France and ran it daily through the second half of 2026. The log passed 2,500 rows by November. This is the public version: identity, sheet IDs and personal thresholds have been moved into a config file. The pipeline, the scoring rubric and the lessons are what actually runs.

## Pipeline

```mermaid
flowchart LR
    A[Read dedup columns<br/>1 sheet call] --> B[12 web searches<br/>in parallel]
    B --> C[LinkedIn discovery<br/>serialized]
    C --> D[Text-only triage<br/>free filters]
    D --> E[Resolve job IDs<br/>click and read URL]
    E --> F[Fetch full JD]
    F --> G{Hard rejects}
    G -- reject --> X[Counted, not written]
    G -- pass --> H[Score 0-100<br/>v4 rubric]
    H --> I[Append rows<br/>1 sheet call]
    I --> J[Report + degradation alarm]
    J --> K[Telemetry row<br/>1 sheet call]
    I -. connector down .-> L[Local CSV<br/>auto-synced next run]
```

A healthy run makes **three** Google Sheets calls: one read and two appends. Every extra call is another chance for a connector to drop mid-run.

## Design decisions

**One scoring spec, shared by two skills.** A second skill (`job-add`) scores single URLs into the same sheet. Before v4, the two used different weights and different thresholds, so the same posting scored differently depending on which skill saw it, and nothing in the sheet recorded which one had. Now both derive from [`references/scoring.md`](references/scoring.md), and every row carries a `scoring_version`.

**Geography is scored by employment entity and travel cadence, not by distance.** Two questions matter: which legal entity signs the contract, and whether on-site days come in blocks you can travel for. Three consecutive days a month in another city is a trip. Three scattered days a week is a relocation. The only location rule that rejects is a legal one: employment anchored in a country where the candidate can't be employed.

**Language counts only as a requirement.** "English required" scores; "English a plus" scores zero. When a phrase is ambiguous, the rubric under-credits rather than over-credits.

**Opacity must not outscore disclosure.** An unstated salary scores the same as the lowest disclosed band. Earlier versions let "not stated" beat a known low figure.

**Growth signals are flagged, never scored.** You can't read growth potential reliably from a job description, and an invented number would look just as trustworthy as the real components.

**Failure is loud.** In one early run, a scan that had silently lost LinkedIn coverage looked identical to a healthy one. The evidence was already in the telemetry. Four ratios now trip a `LINKEDIN_EXTRACTION_DEGRADED` alarm that prints above the results and can't be softened.

## Lessons from running it

The full list is in [`docs/lessons-learned.md`](docs/lessons-learned.md). The ones that generalize:

- **Don't parallelize browser-automation MCP servers.** A browser-driven server isn't an API. Fourteen parallel calls wedged the shared browser profile, and only a restart cleared it. Serial calls, or three in parallel, produced zero failures.
- **Read the page as it really is.** LinkedIn's search page carries no job IDs in the DOM except on the selected card. Tuning queries couldn't fix that. Clicking the card and reading `currentJobId` from the URL could.
- **Read only the columns you need.** Reading the full width of a 2,500-row tab used up the context budget before the search started. Dedup needs three columns.
- **Verify a header live before appending.** A row written from an out-of-date header doc landed shifted by one column and corrupted that day's data.
- **Find the real bottleneck before adding sophistication.** Scanner precision was never the binding constraint on the outcome. What happened downstream was.

## Repository layout

```
SKILL.md                    the skill itself: steps, budgets, fallbacks, report
references/scoring.md       the v4 rubric, the single source of truth
references/sheet-schema.md  sheet columns, telemetry columns, colour rules
config/profile.example.yaml candidate profile and thresholds (copy to profile.yaml)
docs/lessons-learned.md     operational history and why each rule exists
examples/sample-report.md   what a run report looks like (illustrative data)
```

## Using it

1. Copy `config/profile.example.yaml` to `config/profile.yaml` and fill it in. Don't commit your copy.
2. Create a Google Sheet with the two tabs described in [`references/sheet-schema.md`](references/sheet-schema.md), and put its ID in your profile.
3. In Claude, connect Google Sheets, web search and a LinkedIn MCP server. LinkedIn is optional: the web lane runs without it.
4. Add this folder to Claude as a skill.
5. Say "run the job scan". To run it unattended, set it up as a scheduled task.

## Built with

Claude (Agent Skills and MCP), Google Sheets, a browser-automation LinkedIn MCP server, and web search. I designed it and iterated on it over months of daily runs. The text was written with Claude.

## License

MIT

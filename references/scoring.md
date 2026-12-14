# Scoring spec, v4

This file is the single source of truth for filtering and scoring. Every skill that writes to the results tab derives from it. If a skill and this file disagree, this file wins and the skill needs correcting. Change one, change all of them in the same sitting.

Values in `{braces}` come from `config/profile.yaml`.

## Hard rejects

These encode structural impossibility, not preference. Run the cheap ones first.

1. **Duplicate URL.** Already in the sheet → skip.
2. **No description.** No full job description loaded → skip. Never score a posting from its title.
3. **Stale.** Older than **60 days** by the board's own date → reject. Recency is worth only 5 points, nowhere near enough to sink a dead posting on its own. A posting with no date at all is *not* rejected: score recency 1 and flag it `date-unknown`.
4. **Salary below `{salary.floor}`.** Only when a figure is explicitly stated.
5. **Employment anchored outside `{candidate.work_authorisation}`.** The body requires residence, tax residency, right to work or payroll in another country: `must be based in X`, `must reside in X`, `X-based only`, `we hire through our X entity`, `X payroll`, `must have the right to work in X`, and their equivalents in any language.
   - **Not** a reject: a board location tag alone (`Spain (Remote)`), because many such roles are legally EU-hire-anywhere, so read the body. A market or territory (`Iberia`, `DACH`) describes the customers, not the employee. `Preferably based in X` is a −5 modifier.
   - This is the only geography rule that rejects, and it rejects because of the law, not convenience.
6. **Track.** Assign one of `{tracks}` from title and description. If nothing fits → reject. If it's ambiguous between an entry-level sales role and a senior commercial one (`Strategic`, `Key Account`, `Category`, `Revenue Management`) → reject. Historically, ambiguity there has signalled a mismatch, not an opportunity. A "Hospitality" track means hotels, restaurants, travel and accommodation only. Retail customer service and call-centre roles don't count.
7. **Role tier (sales track).**

   | Tier | Examples | Effect |
   |---|---|---|
   | Primary | Commercial, SMB, New Business, Mid-Market or Inside AE | full score |
   | Secondary | Account Manager, Customer Success Manager with a language or regional scope that fits | ×0.9 |
   | Fallback | SDR or BDR with no visible path to AE | capped at 70, colour forced Yellow |
   | Reject | Enterprise, Strategic, Senior or Principal AE; named accounts; people-management or P&L scope | reject |

   The *level* disqualifies, not the year count. "Mid-Market AE, 5 years SaaS" is Primary with a domain penalty. "Enterprise AE, 3 years" is a reject.
8. **Seniority, track-aware.** Sales rejects `Senior`, `Lead`, `Head of`, `Director`, `Principal`, `Key Account`, and `Manager` unless it's a junior account-manager role. Hospitality allows manager level and rejects only `Director`, `General Manager`, `VP` and `Head of`. PM rejects `Senior`, `Lead`, `Principal`, `Group PM`, `VP` and `Chief`.
9. **Experience.** Years are not a proxy for level.
   - Domain-agnostic years (`5+ years B2B sales`) → no penalty.
   - Domain-specific years in a vertical the candidate lacks → a graded penalty in scoring, flagged `domain-gap:<N>yrs <domain>`.
   - Reject only when years come with a level marker (`enterprise`, `named accounts`, `manage a team`, `P&L`, `Director`), or when the posting demands 10+ years in the domain.
   - A mandatory degree level above `{candidate.max_degree_level}` (`Bac+5 obligatoire`) → reject. A range (`Bac+3 à Bac+5`) is not.
10. **Weak-language gate.** For every language in `{candidate.languages.working}` below C1, reject postings that demand native or C1+ level. French example triggers: `français langue maternelle`, `natif`, `parfaite maîtrise du français`, `français irréprochable`, `orthographe irréprochable`, `niveau C1/C2 en français`. Do **not** reject on `français professionnel`, `opérationnel`, `bon niveau` or `B2`. `Français courant` is a −10 modifier. Content-writing roles in that language are rejected as a family.
11. **Languages the candidate doesn't speak**, stated as required → reject. "Italian and English required, Spanish a plus" still rejects, because the requirement is the language the candidate lacks. If the missing language is only "preferred", it's a −5 modifier.
12. **Contract flag.** Permanent or fixed-term → `Standard`. Freelance, interim, seasonal or franchise → `Penalized`.

## Score, 0 to 100

| Component | Max | Logic |
|---|---|---|
| Track fit | 20 | from `{tracks[].fit_points}` |
| Language | 25 | both edge languages genuinely required = 25; one of them = 15; neither = 0 |
| Employment viability and cadence | 20 | ladder below |
| Salary | 20 | bands from `{salary.bands}`; **not stated = same as the lowest band** |
| Contract | 10 | permanent 10, fixed-term 7, penalized 2 |
| Recency | 5 | ≤7 days 5, ≤14 days 4, ≤30 days 2, ≤60 days 1 |

### Language: a requirement, not a nice-to-have

Read about 40 characters around each mention of a language (`English`, `anglais`, `Spanish`, `espagnol`, `bilingual`, `hispanophone`…).

- **Count it** on: `required`, `mandatory`, `must speak`, `fluent in`, `proficient in`, `business-level`, `requis`, `obligatoire`, `exigé`, `maîtrise`, `courant`, `niveau B2/C1/C2`.
- **Don't count it** on: `a plus`, `nice to have`, `preferred but not required`, `un plus`, `un atout`, `apprécié`, `souhaité`, `notions de`.
- If both kinds of marker fall in the same window, or neither does, it isn't counted. Under-credit rather than over-credit.
- Record the matched phrase in `language_detail`.

### Employment viability and cadence, 20 points

| Situation | Points |
|---|---|
| Fully remote, with employment compatible with `{candidate.work_authorisation}` | 20 |
| Within commute reach of `{candidate.base_city}`, in any work mode, including fully on-site | 20 |
| **Blocked** cadence: consecutive on-site days, or a monthly or quarterly trip, anywhere | 18 |
| Weekly travel of 1–2 days to a hub in the same country | 14 |
| Scattered, non-consecutive on-site days at a distance | 8 |

Scattered days score lowest because that pattern is really a relocation. Judge commute reach by the timetable that runs at 8am and 7pm, not by the one fast train a day. For a place not in `{commute.reach}`, give an estimate, say that it's an estimate, and flag `commute unverified`. Never reject silently because you don't know where a place is: a flagged accept costs the candidate a glance, while a silent reject costs the role.

### Modifiers, applied after summing, then clamped to 0–100

| Modifier | Points |
|---|---|
| Travel buy-back where cadence scored 8 or 14: stated salary ≥ `{salary.buyback_tier1}` | +4 |
| … or stated salary ≥ `{salary.buyback_tier2}` (not cumulative) | +8 |
| Employment entity unstated (no word on a local entity, an EOR or EU-wide eligibility). Flag `entity unstated - confirm before applying` | −3 |
| `Preferably based in X`, where X is outside the authorised countries | −5 |
| Borderline commute | −3 |
| `Français courant` (or the equivalent for any weak language) with no hard trigger | −10 |
| A language the candidate lacks, "preferred" rather than required | −5 |
| Domain gap: 4–6 in-domain years / 7+ | −5 / −12 |
| Sales-methodology certification required | −5 |
| Company headquartered in `{candidate.base_city}`'s metro area | +5 |
| Company in `{bonus_networks}` | +3 |

An unstated salary earns no buy-back. If the employer won't say what it pays, the distance isn't paid for yet.

### Colour

| Score | Colour | Meaning |
|---|---|---|
| ≥ 80 | Green | apply this week |
| 60–79 | Yellow | worth investigating |
| 40–59 | Blue | monitor |
| ≤ 39 | Red | skip |

### Growth signals: flagged, never scored

Note these in `language_detail` and in the report: a named progression path (`SDR → AE in 12 months`), a founding or first-in-region role, equity, a named funding round, or a company building its first team in a market the candidate's languages cover.

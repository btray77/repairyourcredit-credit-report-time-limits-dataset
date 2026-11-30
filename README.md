# Credit Report Time Limits and Dispute Deadlines Dataset (FCRA)

How long each kind of negative item can stay on a U.S. consumer credit report, and when the clock starts, from the Fair Credit Reporting Act (15 U.S.C. 1681c) with CFPB and credit-bureau notes where the statute is silent (12 rows). A second file lists 22 legal deadlines for disputes and related steps (for example the 30-day reinvestigation under 15 U.S.C. 1681i). Compiled by **RepairYourCredit.app**; this data drives the site's removal-date calculator.

This is general information, not legal advice. Rows citing a bureau (e.g. Experian) describe bureau policy, not statute.

## Files

### `reporting-time-limits.csv` / `reporting-time-limits.json` (12 rows)

| Column | Definition |
|---|---|
| `id` | Row id |
| `item` | Type of credit report item |
| `limit` | How long it may be reported |
| `clock_starts` | When the reporting period starts |
| `citation` | Statute or source |
| `source_url` | Link to the statute text or source page |
| `note` | Extra note |

### `dispute-deadlines.csv` / `dispute-deadlines.json` (22 rows)

| Column | Definition |
|---|---|
| `id` | Row id |
| `who` | Party with the deadline |
| `deadline_for` | What must be done |
| `time_allowed` | Time allowed |
| `citation` | Statute or source |
| `source_url` | Link to the statute text |

## Sources

- [15 U.S.C. 1681c](https://www.law.cornell.edu/uscode/text/15/1681c) and [15 U.S.C. 1681i](https://www.law.cornell.edu/uscode/text/15/1681i) (Fair Credit Reporting Act; U.S. federal law is in the public domain), plus the other citations linked per row.
- [CFPB](https://www.consumerfinance.gov/) and Experian pages where cited.

## Source and live tool

Source and live tool: [https://repairyourcredit.app/calculators/removal-date/](https://repairyourcredit.app/calculators/removal-date/)

## Last updated

2026-11-30 (data as published on the site page; capture dates noted above).

## License

Compilation licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by RepairYourCredit.app. Please credit "RepairYourCredit.app" and link to https://repairyourcredit.app/calculators/removal-date/.

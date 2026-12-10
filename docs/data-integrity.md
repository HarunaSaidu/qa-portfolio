# Data-integrity checks

Read-only SQL checks that confirm the database keeps CorperCareer's business rules. Each check counts the rows that break one rule; the expected count is **0**. Only counts are recorded here, never rows, names or emails.

- **Queries:** [`sql/data-integrity-checks.sql`](../sql/data-integrity-checks.sql)
- **How they run:** a single `SELECT` per part in the Supabase SQL editor, so they can't change data. Staging first, then production.
- **Rule sources:** the business-rules reference and the defect log (IDs in brackets).

## Results: PPA reports, featured purchases, email, offers, retention (Part A)

| ID | Rule | Staging · 2026-12-09 | Production · 2026-12-09 | Result |
|---|---|---|---|---|
| DI-01 | One PPA report per user per PPA (PROD-09) | 0 | 0 | Pass |
| DI-02 | At most one open pending version per report | 0 | 0 | Pass |
| DI-03 | At most one live approved version per report | 0 | 0 | Pass |
| DI-04a | 'Other' rejections always have a note (REV-08) | 0 | 0 | Pass |
| DI-04b | Only approved or pending versions are superseded | 0 | 0 | Pass |
| DI-10 | No PPA version without its report | 0 | 0 | Pass |
| DI-12 | At most one open featured purchase per listing | 0 | 0 | Pass |
| DI-13 | One weekly email per user per week | 0 | 0 | Pass |
| DI-14a | Offers never redeemed after expiry | 0 | 0 | Pass |
| DI-14b | Offer discounts within 1–90% | 0 | 0 | Pass |
| DI-14c | Discounted price never above list price | 0 | 0 | Pass |
| DI-15a | Sign-in attempt records deleted after 90 days (REV-16) | 0 | 0 | Pass |
| DI-15b | Tracker email answers deleted after 13 months (REV-14) | 0 | 0 | Pass |

**Result column:** **Pass** = 0 in both environments. If a count isn't 0, write **Fail → CCQA-n** with the Jira key of the defect you log for it. Never paste the rows themselves.

## Results: CareerPoints, profiles and trackers (Part C)

These checks also report how many rows the rule applied to. Production row counts are shown only as *exercised*, so no business figures are published; staging counts are test data. A count of 0 checked rows means the data to test the rule doesn't exist in that environment yet, so the check **could not fail**; it is recorded as *Not exercised*, not as a pass.

| ID | Rule | Staging · 2026-12-09 (checked / violations) | Production · 2026-12-09 (rows checked / violations) | Result |
|---|---|---|---|---|
| DI-05a | At most 2 PPA rewards per user per service year (REV-09) | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-05b | A PPA reward reference is paid to a user once only | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-05c | One-time tasks rewarded at most once per user | 6 / 0 | exercised / 0 | Pass |
| DI-06a | Earned CP at most 150 per Lagos month | 6 / 0 | exercised / 0 | Pass |
| DI-06b | CP lot balances between 0 and the starting amount | 7 / 0 | exercised / 0 | Pass |
| DI-06c | Purchased CP never expires | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-06d | Paid top-ups match their pack price and CP | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-07a | Names at most 120 characters (REV-03) | 38 / 0 | exercised / 0 | Pass |
| DI-07b | NYSC batch year 2000 to next year (REV-01) | 1 / 0 | exercised / 0 | Pass |
| DI-07c | Only the 5 known interests stored (REV-04) | 6 / 0 | exercised / 0 | Pass |
| DI-07d | Stage matches NYSC status | 33 / 0 | exercised / 0 | Pass |
| DI-07e | Skills ≤ 20, preferred fields ≤ 5, locations ≤ 10 | 47 / 0 | exercised / 0 | Pass |
| DI-07f | Profile links https and ≤ 300 characters | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-08a | Open to employers only with a verified email | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-08b | Open to employers records the wording agreed to | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-08c | Employer accounts never open to employers | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |
| DI-09 | Every profile row has an Auth user | 47 / 0 | exercised / 0 | Pass |
| DI-11a | One tracker per user per listing | 3 / 0 | exercised / 0 | Pass |
| DI-11b | Only active trackers have a next question time | 0 / 0 | exercised / 0 | Pass in production; not exercised in staging |

**Result column:** **Pass** = checked above 0 and violations 0 in both environments. **Not exercised in <env>** = 0 rows checked there. **Fail → CCQA-n** = violations above 0, with the Jira key of the defect you log.

## Notes

- DI-05a and DI-05b were corrected on 9 Dec 2026. The first production run showed that PPA reward references are not bare report ids, so the original DI-05a join matched no rows and its 0 could not fail. A masked look-up of the reference formats (Part B3) showed two shapes: older rewards carry the service year in the reference, newer ones carry the report id. The corrected check covers every PPA reward in production with 0 violations. The lesson is built into every check: a zero only counts when rows were actually checked.
- Part A was written before the checked-rows column was added, so it reports violations only.
- On staging, CareerPoints data is thin (no top-ups, no PPA rewards, no purchased CP as of 9 Dec 2026), so 9 of the 19 Part C checks were *Not exercised* there on 9 Dec 2026. Running the Qase cases that create that data (CP-01 top-ups, PP-03 PPA rewards, PR-04 links, PR-05 Open to employers, TR-03 stopped trackers) and then re-running Part C will exercise them.

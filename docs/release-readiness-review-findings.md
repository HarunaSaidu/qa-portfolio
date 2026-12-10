# Release readiness: December 2026 review fixes

**Decision: Go.** The release fixed 14 of 16 defects found by code review against the business rules (2 deferred by decision), with no user affected before or after. It went live in production on **6 Dec 2026, between 21:31 and 22:04 Lagos**. Production now runs commit `36e0f46`, which contains it. Post-release checks on 9 Dec found the migration in place, the rate limiter recording, and 0 violations across 32 data-integrity checks.

**How this report was made.** The go/no-go below was written on 9 Dec 2026, after the release, from evidence recorded before it. No go-live checklist was written for this release; that gap is recorded as an action at the end. Facts come from three places, marked in the Source column: **Repo** (code, git history, the defect record), **Live** (read-only queries and the public health endpoint, 9 Dec), and **Owner** (my own account, where nothing else records it).

| | |
|---|---|
| **Release** | PR #63 "Fix/review findings" (merge `4de9258`, 5 Dec 2026 15:25) and PR #64 (docs only, merge `eb24b83`, 6 Dec 2026 21:31) |
| **Branch base** | `main` at `ae7052c` |
| **Defect record** | 16 findings, REV-01 to REV-16 in Jira |
| **Environment path** | Throwaway Postgres → staging (`11399fe`, 6 Dec) → production |

## Scope

| Area | Change |
|---|---|
| Defects fixed (14) | Validation ranges and limits made consistent across browser, server and database (REV-01 to REV-05, REV-07, REV-11, REV-15); popup account check before the disposable check (REV-06); PPA "Other" note enforced by the database (REV-08); PPA reward limit enforced under a database lock (REV-09); privacy policy matched to retention code (REV-13, REV-14); rate limits on signup and sign-in, and one answer on `/login` for any address (REV-16) |
| Deferred by decision (2) | REV-10, three definitions of "complete profile" (product decision); REV-12, featured numbers hard-coded in the Terms (rule: don't change those settings without a Terms update) |
| Migration | `20261205000001_review_findings`: the `auth_attempts` table and limiter function, the "Other needs a note" constraint, the locked PPA reward function. Service role only; nothing granted to browser keys |
| Configuration | `AUTH_RATE_LIMIT_PER_EMAIL` (6), `AUTH_RATE_LIMIT_PER_IP` (100), `AUTH_RATE_LIMIT_WINDOW_SECONDS` (3600). All optional; defaults apply |
| Legal | Privacy policy updated (approved 5 Dec 2026); `LEGAL_VERSION` 2026-12-03 → 2026-12-05 |

## Go/no-go criteria and evidence

Criteria from the test strategy, section 5.

| Criterion | Evidence before release | Met? | Source |
|---|---|---|---|
| No critical or high defect open in scope | Both High findings (REV-04, REV-16) fixed; none Critical | Yes | Repo |
| Medium and low defects fixed or deferred in writing | 12 fixed; REV-10 and REV-12 deferred with a recorded decision | Yes | Repo |
| Each fix proven by a test that fails first | 17 of 17 before/after probes fail on `ae7052c` and pass on the fix | Yes | Repo |
| Business-rule logic checks | 99 of 99 passed | Yes | Repo |
| Migration rehearsed | Throwaway Postgres (all 133 migrations): logic, two-session race, rollback, re-apply, logic again, all passed. Applied on staging; rolled back and re-applied once there | Yes | Repo |
| Permission check | 203 passed, 0 failed on staging, including 8 new deny rows for the new table and functions | Yes | Repo |
| Affected end-to-end specs | 98 passed, 1 failed (a timing-sensitive employer test); that file then passed 9 of 9 | Yes | Repo |
| Full end-to-end suite | 277 passed, 6 failed, 3 skipped, 14 not run. Each failure was outside the changed code (network suspended on the test machine, timeouts) and the 4 affected files re-ran 49 of 49. The flaky test was logged (TEST-01) and later fixed | Yes, with failures explained | Repo |
| Typecheck, lint, build | Clean | Yes | Repo |
| Live data needs no change | Read-only counts on 5 Dec: 0 affected rows for every finding; interests clean-up dry run 0 rows | Yes | Repo |
| Staging running the release | `/api/health` reported `11399fe` on 6 Dec; installed-app check on Android passed | Yes | Repo |
| Written go-live order | None written | **No** | Repo |

**Decision:** Go. Every quality criterion was met. The missing written go-live order was a process gap, not a quality one. The safe order was migration first: it only adds objects (and a placeholder note on any blank 'Other' decision, of which there were none), so the old app runs unaffected beside it.

## Risks and how they were handled

| Risk | Handling |
|---|---|
| App deployed before the migration | The rate limiter fails open, so signup and sign-in keep working. Approving a PPA report calls the new reward function, so approvals would fail until the migration ran: apply the migration first |
| Rate limits block real users | 6 attempts per email and 100 per IP per hour; plain 429 with `Retry-After`; limits can be changed by environment variable |
| `/login` change confuses existing users | The single answer offers "No account yet? Create one"; wording approved before release |
| Privacy policy out of date at ship time | Updated in the same release |

## Rollback plan

1. **App:** `deploy.sh --rollback` on the production instance redeploys the previous image (about a minute; blue/green swap). Revert the app **first**.
2. **Database:** `supabase/rollbacks/20261205000001_review_findings.rollback.sql` drops the new function, constraint, limiter function and table, and removes the migration record. Placeholder review notes stay.
3. **Rehearsal:** the database rollback and re-apply passed on the throwaway database. On staging only a schema change was rolled back and re-applied, not the full app-plus-database rollback. Rollback was not needed.

## Go-live timeline (Africa/Lagos)

| When | Event | Source |
|---|---|---|
| 5 Dec 2026, 15:25 | PR #63 merged to `main` | Repo |
| 6 Dec 2026 | Staging runs `11399fe`; checks pass | Repo |
| 6 Dec 2026, 21:31 | PR #64 merged (docs only) | Repo |
| 6 Dec 2026, by 22:04 | Production `/api/health` reports `eb24b83`: the release is live | Owner (checked 21:04 UTC) |
| 6 Dec 2026, 23:22:36 | First rate-limiter record in `auth_attempts`: the migration is in place and the limiter is recording | Live |
| 7 Dec 2026, 19:53 | PR #65 merged (test and security housekeeping) | Repo |
| 7 Dec 2026, ~20:02 | Current production container started (redeploy with PR #65) | Live |

The deploy happened between the PR #64 merge (21:31) and the health check (22:04). The migration's exact apply time isn't recorded, because production has no migration history table; its objects were in place by 23:22 at the latest. See actions.

## Post-release verification

| Check | Result | When | Source |
|---|---|---|---|
| Production health endpoint | Reports `36e0f46`, which contains this release | 9 Dec 2026 | Live |
| Migration objects present | `auth_attempts`, `auth_attempt()`, `cp_earn_ppa_report()` and the "Other needs a note" constraint all exist | 9 Dec 2026 | Live |
| Rate limiter working | Recording attempts on all three signup and sign-in routes since 6 Dec | 9 Dec 2026 | Live |
| Data integrity | 32 read-only checks, 0 violations in production, including the PPA reward limit (REV-09), the "Other" note (REV-08), interests (REV-04), names (REV-03) and batch years (REV-01) | 9 Dec 2026 | Live; [data-integrity.md](data-integrity.md) |
| API tests on staging | 33 requests, 178 assertions: rate limit returns 429 on the 7th attempt; `/login` gives the same answer for any address; the review fixes it covers (REV-03, REV-04, REV-06, REV-16) behave as specified. One response-time observation logged (TEST-02) | 8 Dec 2026 | [postman/](../postman/) |
| Sentry since release | No new issues | 6–9 Dec 2026 | Owner |
| Production smoke checks | Health endpoint confirmed the release commit (`eb24b83`) at 22:04 on 6 Dec. No other smoke checks were recorded on the day | 6 Dec 2026 | Owner |

## Open items after release

| Item | Owner action |
|---|---|
| `LEGAL_VERSION` should move to the ship date if later than 5 Dec (privacy review note). The release shipped on 6 Dec | Decide whether to move it to 2026-12-06; a Low follow-up |
| REV-10 and REV-12 deferred | Revisit with the next CareerPoints change and the next Terms update |
| Weekly email of 8 Dec not sent: the week was closed with no sends, found during these post-release data checks | **Not caused by this release.** An old Vercel deployment, unpaused automatically on 7 Dec, ran an outdated job against live data. Contained on 9 Dec; see [incident-old-deployment-8-dec.md](incident-old-deployment-8-dec.md) |

## Actions for future releases

1. **Write the go-live order before deploying:** migration first or app first, environment variables, the checks to run after, and the rollback trigger.
2. **Record each production deploy:** tag the release commit and note the deploy time and the migration apply time. Production has no migration history table, so nothing else records them.
3. **Run the post-release checks on the day,** not afterwards: health commit, smoke checks of the changed flows, Sentry review, data checks.
4. **Give the live read-only role access to the tables the checks need,** so production checks never need an admin connection.

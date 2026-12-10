# QA portfolio — Haruna Mohammed

Test strategy, test design, defect management, API tests, data checks and release evidence for **CorperCareer**, a live career platform I founded and run (about 1,400 accounts), plus a mobile test pack for **HACA**, a Flutter prototype I built.

Everything here is real work on real systems. All testing runs on staging; production is only ever read, as counts. No secrets, internal URLs or personal data are published.

## At a glance

| Evidence | What it shows | Where |
|---|---|---|
| Test strategy and risk-based plan | 11 risks scored by likelihood × impact, each mapped to defects already found and to the tests that cover it; test levels, environments, entry/exit and go/no-go criteria | [docs/test-strategy.md](docs/test-strategy.md) |
| Test design: signup and popup | 24 cases from equivalence partitioning and boundary values: 51 partitions and 16 boundary values, all covered; traceability to requirements and defects | [test-design/signup-popup.md](test-design/signup-popup.md) |
| Test design: core flows | 23 cases with decision tables (Open to employers, listing go-live, PPA conditionals) and state transition tables (application tracker, PPA report versions, employer verification), coverage gaps stated | [test-design/core-flows.md](test-design/core-flows.md) |
| Mobile test pack (HACA) | 18 cases, a device compatibility matrix (Android 7–16, iOS) and 16 defects found by static review | [test-design/haca-mobile.md](test-design/haca-mobile.md) |
| Test management | All 65 cases in Qase with steps, expected results, technique and requirement tags | [docs/evidence/qase/](docs/evidence/qase/) |
| Defect log and metrics | 32 defects in Jira: 16 found in production, 16 found by static review before any user was affected, each with root cause and fix verification; plus 2 test-process issues. Dashboard by severity, priority and detection phase | [docs/evidence/jira/](docs/evidence/jira/) |
| API tests | Postman collection of 33 requests and 178 assertions against staging: status codes, auth, cookie security flags, tampered and wrong-purpose tokens, webhook signature rejection, response schemas, account-enumeration and rate-limit checks. Runs nightly with Newman in GitHub Actions | [postman/](postman/) · [workflow](.github/workflows/api-tests.yml) · [latest report](reports/api-report.html) |
| Data-integrity checks | 32 read-only SQL checks of business rules on staging and production, each reporting rows checked as well as violations, so a check that couldn't fail is never counted as a pass | [docs/data-integrity.md](docs/data-integrity.md) · [sql/](sql/data-integrity-checks.sql) |
| Release readiness | Go/no-go evidence, rollback plan and post-release checks for a real release | [docs/release-readiness-review-findings.md](docs/release-readiness-review-findings.md) |
| Incident write-up | Root-cause analysis of a failed 1,189-email run (AWS SES AccessDenied) and what now prevents a repeat | [docs/incident-weekly-email.md](docs/incident-weekly-email.md) |
| Incident write-up | An old deployment, unpaused by its host, ran outdated jobs with live keys and cancelled a week's emails; found by my own post-release data checks | [docs/incident-old-deployment-8-dec.md](docs/incident-old-deployment-8-dec.md) |

## CorperCareer: the system under test

A career platform for Nigerian graduates before, during and after NYSC: matched opportunities, a weekly opportunity email, AI CV review, an application tracker, PPA reports and an installable PWA. Employers verify, post and pay to feature listings; payments run through Paystack.

**Stack:** Next.js 16 (TypeScript), Supabase (Postgres with row-level security, Auth), AWS Lightsail with Docker blue/green deploys, GitHub Actions, Cloudflare, Resend and Amazon SES, Sentry, PostHog.

**Environments:**

| Environment | Used for |
|---|---|
| Throwaway local Postgres | Every migration: apply, roll back, re-apply |
| Staging | All functional, API and non-functional testing. Its own database, password-protected site, test personas, an email outbox (no real email is sent), Paystack test mode and a stand-in for the AI API |
| Production | Read-only, counts-only checks after release. Never tested against |

**Automated checks that already guard it:** about 300 Playwright end-to-end tests on staging, 203 row-level-security and grant checks, fast logic checks for business rules, 360px screenshot audits for UI changes, and a build check that fails if a scheduled-job step goes missing.

## How I work, and how I use AI

I'm the sole engineer, and I own quality end to end. I build with an AI coding agent (Claude Code). My part is the quality decisions:

- writing requirements and acceptance criteria, and keeping a business-rules reference that the tests are designed from;
- deciding what must be tested and how deeply (the test strategy);
- reviewing every test report and the evidence behind it, rather than trusting a summary;
- triaging defects and setting severity and priority;
- deciding go/no-go, applying production migrations, and checking each release afterwards.

The agent writes much of the code and the automated tests to that brief, and I verify its claims. Example: the first version of one SQL check here returned 0 while checking nothing. I caught it because every check reports how many rows it examined, then fixed it and re-ran it ([docs/data-integrity.md](docs/data-integrity.md)).

The test designs, Qase cases, Jira log and data checks in this repo were designed and run by me; the Postman collection was generated from the API contract and then run, debugged and reviewed by me.

## What's in progress

- **Manual execution of the 65 Qase cases** is in progress; runs and their reports are added under `docs/evidence/qase/` as they complete.
- **HACA device run** (LG Q60, Android emulators) is planned; the compatibility matrix fills in once it's done. iOS can't be tested without a Mac.
- **Lighthouse, axe and OWASP ZAP baseline scans** of staging are next.

## Repository layout

```
docs/
  test-strategy.md              risk-based test plan
  data-integrity.md             SQL check results, staging and production
  release-readiness-*.md        go/no-go and post-release evidence
  incident-*.md                 two incidents with root-cause analysis
  evidence/                     redacted screenshots: Qase, Jira, reports
test-design/                    EP, BVA, decision tables, state transitions
postman/                        collection + empty environment template
sql/                            read-only data-integrity checks
reports/                        Newman HTML report (no headers or bodies)
.github/workflows/api-tests.yml nightly API run against staging
```

## Contact

Haruna Mohammed · Lagos, Nigeria · [LinkedIn](https://www.linkedin.com/in/haruna-mohammed-267607245/) · [GitHub](https://github.com/HarunaSaidu)

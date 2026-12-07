# CorperCareer: test strategy and risk-based test plan

| | |
|---|---|
| **Product** | CorperCareer (corpercareer.com): a career platform for Nigerian graduates before, during and after NYSC |
| **Users** | About 1,400 graduate accounts, plus employers and admins |
| **Stack** | Next.js 16 (TypeScript), Supabase (Postgres with row-level security, Auth), AWS Lightsail with Docker blue/green deploys behind Caddy and Cloudflare, GitHub Actions, Paystack, Resend and Amazon SES, Sentry, PostHog |
| **Owner** | Haruna Mohammed, founder and lead engineer; owns quality and releases |
| **Version / date** | 1.0, 6 December 2026 |

---

## 1. Purpose and scope

This document sets out how CorperCareer is tested: what is tested, how deeply, where, and what has to be true before a release goes live. Test depth follows **risk**. The areas where a failure would hurt users most, or where defects have already been found, get the most testing.

**In scope**

| Area | Main flows |
|---|---|
| Signup and sign-in | `/get-started` steps 1–2, the listing popup, `/welcome`, `/login`, sign-in links and codes |
| Profile | Profile editor, completeness, "Open to employers" |
| Listings and matching | Browsing, filters, match rules, alerts |
| Email | Weekly opportunity email, featured emails, top-up recovery emails, unsubscribe links |
| CareerPoints and payments | Top-ups through Paystack (test mode), passes, rewards, limits |
| Application tracker | Stages, questions, weekly email answers |
| PPA reports | Submit, edit (versions), admin review, rewards |
| Employers and admin | Employer verification, listing review, featured listings, refunds |
| Platform | PWA install, mobile layout (360px), in-app browsers, privacy and retention |

**Out of scope:** load and stress testing beyond basic Lighthouse checks; penetration testing beyond an OWASP ZAP baseline scan (a specialist would be brought in); third-party services themselves (Supabase Auth, Paystack, SES). Only how CorperCareer uses them is in scope.

---

## 2. Risk analysis

**Scoring:** likelihood (L) and impact (I) are each rated 1–3. Risk = L × I.
- **6–9 High:** automated tests at more than one level, manual cases, exploratory testing, and checks after every release.
- **3–4 Medium:** automated tests at one level plus manual cases.
- **1–2 Low:** covered by regression and exploratory testing.

The evidence column cites real defects from the defect log (`PROD-` production defects, `REV-` defects found by code review).

| # | Risk | L | I | Score | Evidence | How it's tested |
|---|---|---|---|---|---|---|
| R1 | Someone gets into or changes another person's account (identity, session, permissions) | 2 | 3 | **6 High** | PROD-01, REV-16 | Permission tests on staging (203 row-level security and grant checks); e2e signup identity tests; Postman auth and tampered-token tests; ZAP baseline; manual cases SU-10, PU-08 |
| R2 | User data lost or saved wrongly | 2 | 3 | **6 High** | PROD-02, PROD-09, REV-01, REV-03, REV-04 | Boundary and partition cases on every form; server-side validation checks; database constraints tested on a throwaway database; SQL integrity checks |
| R3 | Emails not sent, sent twice or broken (weekly email, alerts, sign-in) | 3 | 3 | **9 High** | PROD-06, PROD-07, PROD-13 | Logic checks for send, stop and retry rules; staging email outbox; send-a-test-email check after release; "matched but undelivered" monitor; 360px rendering check |
| R4 | Money or CareerPoints wrong (top-ups, passes, rewards, discounts) | 2 | 3 | **6 High** | REV-09 | Paystack test mode on staging; webhook signature tests (Postman); decision tables for passes and discounts; SQL checks (no double rewards); database lock tested with two sessions at once |
| R5 | A release or config change breaks production (migrations, env vars, scheduled jobs, proxy) | 3 | 3 | **9 High** | PROD-03, PROD-04, PROD-05, PROD-07, PROD-14 | Migration rehearsal (local throwaway DB → rollback → re-apply → staging → production); startup config checks; build check for scheduled-job steps; written go-live order; checks after each release |
| R6 | Mobile layout, PWA or in-app browsers block a key action | 3 | 2 | **6 High** | PROD-08, PROD-10, PROD-11, PROD-12, PROD-13 | Screenshot audits at 360px for every UI change; cross-browser and device matrix; e2e specs for blocked storage, the cookie banner and the PWA |
| R7 | Abuse of public routes (signup spam, account enumeration) | 2 | 2 | **4 Medium** | REV-16 | Rate-limit boundary tests (6/7 attempts); same-answer check on `/login`; ZAP baseline |
| R8 | What we tell users (copy, Terms, privacy policy) doesn't match what the system does | 2 | 2 | **4 Medium** | PROD-15, REV-11, REV-13, REV-14 | Review of copy and policies against the business rules; retention sweep against the privacy policy |
| R9 | Matching shows wrong or irrelevant listings | 2 | 2 | **4 Medium** | — | Decision table for the match rules (stage, class, HND, discipline, location, work mode); exploratory testing |
| R10 | Accessibility barriers on core flows | 2 | 2 | **4 Medium** | — | axe scans and Lighthouse accessibility on core pages; keyboard-only run through signup |
| R11 | Slow pages on low-end phones and mobile data | 2 | 1 | **2 Low** | — | Lighthouse performance on key pages; regression |

---

## 3. Test levels and types

| Level | What | Tools | Who / when |
|---|---|---|---|
| **Static testing** | Code and copy reviewed against the business-rules reference; requirements and acceptance criteria reviewed before building | Business-rules reference, review checklists | Before every change; a full review in December 2026 found 16 defects (REV-01 to REV-16) |
| **Component / logic** | Business rules: limits, email routing, retry and stop rules, token checks, year ranges | Fast TypeScript check scripts | Every change to the rule |
| **Integration** | Database migrations, row-level security and grants, database functions under concurrency | Throwaway local Postgres/Supabase; staging permission check | Every migration |
| **System (end to end)** | User journeys through the browser | Playwright suite (about 300 tests) on a production build against staging | Affected specs for every change; full suite before every release |
| **API** | Status codes, auth required or not, tampered tokens, webhook signatures, response schemas | Postman collection, run by Newman in GitHub Actions | Every release; nightly in CI |
| **Manual** | Designed test cases (EP, BVA, decision tables, state transitions) and exploratory sessions | Qase | New features and releases that touch high-risk areas |
| **Non-functional** | Performance, accessibility, basic security, mobile layout, compatibility | Lighthouse, axe, OWASP ZAP baseline, 360px screenshots, device matrix | Before releases that change UI or routes |
| **Acceptance / production checks** | Smoke checks and data checks after release | Read-only, counts-only SQL; Sentry; health endpoint | After every release |

**Test design techniques:** equivalence partitioning and boundary value analysis for inputs and limits; decision tables for rules that combine conditions (instant session, match rules, discounts); state transitions for lifecycles (application tracker, PPA report versions, featured purchases, employer verification). Error guessing and exploratory testing are drawn from the defect history.

**Confirmation and regression:** every fixed defect gets a test that fails on the old code and passes on the fix. The December review had 17 such checks, all failing on `ae7052c` and all passing on the fix. The affected e2e specs, then the full suite, are re-run before release.

---

## 4. Environments and test data

| Environment | Used for | Rules |
|---|---|---|
| Local throwaway Postgres/Supabase | Migrations, constraints, concurrency tests | Rebuilt for every migration test: apply, roll back, re-apply |
| **Staging** | All functional, API and non-functional testing | Its own Supabase project; password-protected; email outbox (no real email sent); Paystack test mode; a stand-in for the AI API; seeded test personas (new graduate, serving corps member, verified employer, admin and others) |
| Production | Checks after release only | **No testing against production.** Read-only, counts-only SQL; no personal data is read out or recorded |

**Test data:** each test case uses its own new address (`qa+<case>-<run>@…`). Unusual data, such as an account on a disposable domain, is created directly in staging. Test evidence never shows personal data, secrets, tokens or internal URLs.

---

## 5. Entry and exit criteria

**Entry, before testing a change on staging**
- Requirements and acceptance criteria are written, and the business-rules reference is updated.
- Migrations have passed the throwaway-database rehearsal.
- The build is deployed to staging and its commit is recorded.
- Typecheck, lint and build pass.

**Exit: release go/no-go**

| Criterion | Go when |
|---|---|
| Critical and high defects | None open in the release's scope |
| Medium and low defects | Each one fixed, or deferred with a written decision |
| Automated suites | Affected specs pass; full suite passes, with any flaky test logged and re-run green |
| Manual cases | All high-priority cases for the changed areas executed and passed in Qase |
| Permission check | 0 failures on staging |
| Migrations | Applied on staging; rollback step written down |
| Go-live order | Written: migrations before deploy, env vars, rollback steps, checks after release |
| Non-functional | No new serious accessibility or ZAP findings on changed pages |

**After release:** health endpoint reports the new commit; smoke checks of the changed flows; Sentry free of new errors for 24 hours; counts-only data checks. The release-readiness report records the result.

---

## 6. Defect management

**Tool:** Jira. Every defect records environment, where it was detected (production, code review, static review, regression run), steps to reproduce, expected vs actual, evidence, root cause, fix and fix verification.

**Severity (potential impact)**

| Severity | Meaning |
|---|---|
| Critical | Security breach or loss of data across accounts |
| High | Blocks users from a core flow or exposes accounts |
| Medium | Stores wrong data, pays a money-like value wrongly, or misstates what we do in a legal text |
| Low | Inconsistency with little effect on users |

**Priority (actual impact, decides order of work)**

| Priority | Meaning |
|---|---|
| P1 (Highest) | Users affected now |
| P2 (High) | Exposure anyone could reach, or published text that is wrong, with no user known to be affected |
| P3 (Medium) | Latent; needs a hand-made request or a rare event |
| P4 (Low) | No user impact |

Severity and priority are set separately. Privacy-policy mismatches, for example, are low effort and medium severity but high priority, because they are claims made to users.

**Lifecycle:** To Do → In Progress (fix built and verified on staging) → Done (released and checked in production). A deferred defect stays open with a written decision.

---

## 7. Metrics and reporting

- **Defects** by severity, by priority, by area and by detection phase. Detection phase shows how many defects were caught before users saw them.
- **Test execution** per run: planned, passed, failed, blocked; pass rate; failures linked to defects.
- **Coverage:** partition, boundary and requirement coverage per test design; requirements → test cases → defects traceability.
- **Flaky tests:** logged as tasks; a test is "fixed" after 10 consecutive green runs.
- **Release reports:** a go/no-go record before each release and a results record after it.

---

## 8. Roles and ways of working

I am the sole engineer and own quality end to end. I build with an AI coding agent (Claude Code). I am responsible for:
- writing the requirements and acceptance criteria, and keeping the business-rules reference up to date;
- deciding what must be tested and how deeply (this document);
- reviewing every test report and the evidence behind it, rather than trusting a summary;
- triaging defects, setting severity and priority, and deciding go/no-go;
- applying production migrations and doing the checks after release.

The agent writes much of the code and automated tests to that brief. The manual test design, test execution in Qase, the Postman tests and the defect log in this portfolio are my own work.

---

## 9. Tools

| Purpose | Tool |
|---|---|
| Test management | Qase |
| Defect tracking and metrics | Jira |
| End-to-end automation | Playwright |
| API testing | Postman, Newman, GitHub Actions |
| Data checks | SQL (Postgres), read-only |
| Accessibility | axe, Lighthouse |
| Performance | Lighthouse |
| Security (basic) | OWASP ZAP baseline scan; row-level security permission checks |
| Browser and mobile | Chrome DevTools (device toolbar, Network, Application), real Android device |
| Monitoring | Sentry, PostHog, custom delivery monitors |

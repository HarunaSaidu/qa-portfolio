# Test design: core flows (profile, CareerPoints, tracker, email, PPA reports, admin)

| | |
|---|---|
| **Test basis** | CorperCareer business-rules reference (`main` at `ae7052c`, 4 Dec 2026), updated with the December 2026 review fixes (`fix/review-findings`, staging commit `11399fe`) |
| **Techniques** | Decision tables, state transition testing, boundary value analysis (2-value), equivalence partitioning |
| **Environment** | Staging only. Changing data on staging to set up a test (for example moving a tracker's next question time) is allowed; production is never touched. |
| **Companion file** | `test-design/signup-popup.md` (BR-01 to BR-13, SU and PU cases) |
| **Author / date** | Haruna Mohammed, 7 December 2026 |

---

## 1. Requirements

| ID | Requirement |
|---|---|
| BR-14 | Profile years: NYSC batch 2000 to current year + 1; graduation 1970 to current year + 6; certification 1970 to current year + 1 (Lagos time). Out of range is a field error, never a 500. |
| BR-15 | Skills: 0–20 items, each 1–40 characters, duplicates removed ignoring case. |
| BR-16 | Education 0–5 entries; experience 0–15; experience end month empty (current) or on/after the start. |
| BR-17 | Profile links: https only (http upgraded), stored URL max 300, no credentials, hostname has a dot; LinkedIn must be linkedin.com, GitHub must be github.com. |
| BR-18 | Open to employers: graduate accounts only; turning ON needs a verified email and the current wording version (2026-11-24); turning OFF is always allowed. |
| BR-19 | Completeness score weights, including partial credit for skills (1–2 → 5, 3+ → 10) and preferences (either → 5, both → 10). |
| BR-20 | Top-ups: exactly 4 packs (₦500/50 CP, ₦1,000/105, ₦2,500/275, ₦5,000/575); no custom amounts; purchased CP never expires. |
| BR-21 | Paystack webhook events are accepted only with a valid signature. |
| BR-22 | Passes: a second pass of the same tier queues after the first; not enough CP → shortfall, nothing charged. |
| BR-23 | Tracker question transitions (q1–q4) as in the state table below. |
| BR-24 | Tracker: ask later 3/7/14 days (default 7); stop asking (twice → 409); manual update to any stage; hired / declined_offer / not_selected / didnt_apply set done. |
| BR-25 | Unsubscribe links are scoped to one kind of email and never expire. |
| BR-26 | Weekly-email tracker answer link: signed, 30 days; recorded by a POST from the page (scanners record nothing); same answer → no change; stale link → not recorded. |
| BR-27 | PPA report form: days per week 3–6; tip 0–300; batch year 2015 to current year + 1; relevance and learning 1–5; reason required if rejected before; regularity required for a paid stipend band. |
| BR-28 | PPA report versions and one report per user per PPA (state table below). |
| BR-29 | PPA reward: 30 CP on a report's first approval only; at most 2 per service year. |
| BR-30 | Submitting a PPA report needs sign-in (401 sign_in: true). |
| BR-31 | Admin PPA rejection: reason Other needs a note; note 0–500 characters. |
| BR-32 | Employer verification: more_info (stays pending), reject and suspend need a 5+ character note; suspend only for verified employers and takes live listings down. |
| BR-33 | A listing goes live only when it is approved and its employer is verified; changes and reject need a 5+ character note. |

---

## 2. Decision tables

### 2.1 Open to employers (BR-18) → PR-05

| Condition / outcome | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| Account is a graduate | Y | Y | Y | Y | N |
| Action | ON | ON | ON | OFF | ON |
| Email verified | Y | Y | N | – | – |
| Wording version is current | Y | N | – | – | – |
| **Result** | Saved | 409 `stale_wording` | 403 `email_not_verified` | Saved | 403 |

`–` = doesn't matter. 5 rules, all covered by PR-05 (100%).

### 2.2 Listing goes live (BR-33) → AD-02, AD-03

| Condition / outcome | R1 | R2 | R3 |
|---|---|---|---|
| Listing approved | Y | Y | N |
| Employer verified | Y | N | – |
| **Result** | Live | Not live (goes live when the employer is verified) | Not live |

R1: AD-03 step 2. R2: AD-03 steps 1 and 4, AD-02 step 4. R3: covered by the submitted state in AD-03 setup. 3 rules (100%).

### 2.3 PPA report conditional fields (BR-27) → PP-01

| Condition / outcome | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Rejected before | Y | Y | N | N |
| Reason given | Y | N | – | – |
| Stipend band is paid | – | – | Y | Y |
| Regularity given | – | – | Y | N |
| **Result** | Accepted | Refused | Accepted | Refused |

PP-01 runs R2 and R4 directly; R1 and R3 are run whenever a valid report is submitted with those answers (PP-02). 4 rules (100%).

### 2.4 Popup instant session (BR-11), design only

An instant session is given only when **all** of these hold: the account exists; it isn't an admin address; it's a graduate account; it hasn't had an instant session; its email isn't already proved; it has never signed in; it's 30 minutes old or less. Each failed condition is one rule (8 rules in all).

- Run manually: all hold (PU-01), already used (PU-08), older than 30 minutes (PU-09), no account (PU-02, no cookie issued).
- The other 4 rules need accounts in states the UI can't create. They're covered by the automated logic checks in the codebase; that is stated here, not claimed as manual coverage.

---

## 3. State transition tables

### 3.1 Application tracker questions (BR-23, BR-24) → TR-01 to TR-04, EML-02

| From | Event (answer) | To | Status | Covered by |
|---|---|---|---|---|
| clicked | q1 yes | applied (q2 now) | active | TR-01 |
| clicked | q1 not yet | clicked (ask later) | active | TR-03 |
| clicked | q1 no (+ reason) | didnt_apply | done | TR-02 |
| applied / awaiting_response | q2 not yet | awaiting_response | active | — |
| applied / awaiting_response | q2 interview | interviewing (q3 now) | active | TR-01, EML-02 |
| applied / awaiting_response | q2 offer | offer (q4 now) | active | — |
| applied / awaiting_response | q2 not selected | not_selected | done | — |
| interviewing | q3 offer | offer (q4 now) | active | TR-01 |
| interviewing | q3 not selected | not_selected | done | — |
| interviewing | q3 waiting | interviewing (later) | active | — |
| offer | q4 took it | hired | done | TR-01 |
| offer | q4 declined | declined_offer | done | — |
| offer | q4 deciding | offer (later) | active | — |
| any | manual update | any stage | done if terminal | TR-04 |
| active | stop asking | same stage | stopped | TR-03 |
| stopped | stop asking | — | 409 (invalid) | TR-03 |

**Coverage:** 9 of 16 transitions (56%) by these cases. The 7 marked — are single extra answers on the same screens; add them as rows to TR-01 when time allows, or run them in an exploratory session. The invalid transition (stop twice) is covered.

### 3.2 PPA report versions (BR-28) → PP-02

| From | Event | To | Covered by |
|---|---|---|---|
| (none) | submit | pending | PP-02 step 1 |
| pending (open) | edit | pending, updated in place | PP-02 step 2 |
| pending | approve | approved, live; previous live superseded; first approval time set once | PP-02 step 3 |
| approved (latest) | edit | new pending; approved stays live | PP-02 step 4 |
| pending | reject | rejected; live unchanged | PP-02 step 5 |
| rejected (latest) | edit | new pending | PP-02 step 6 |

**Coverage:** 6 of 6 transitions (100%).

### 3.3 Employer verification (BR-32) → AD-02

| From | Event | To | Covered by |
|---|---|---|---|
| pending | more_info (note 5+) | pending | AD-02 steps 1–2 |
| pending | verify | verified | AD-02 step 4 |
| pending | reject (note 5+) | rejected | — |
| verified | suspend (note 5+) | suspended; live listings come down | AD-02 step 5 |
| pending | suspend | not allowed | AD-02 step 3 |

**Coverage:** 4 of 5 transitions, including the invalid one (80%). Reject is left for exploratory testing.

---

## 4. Boundary values

| Input | Range | Values | Case |
|---|---|---|---|
| NYSC batch year | 2000–2027 | 1999 ✗ · 2000 ✓ · 2027 ✓ · 2028 ✗ | PR-01 |
| Skills count | 0–20 | 20 ✓ · 21 ✗ | PR-02 |
| Skill length | 1–40 | 40 ✓ · 41 ✗ | PR-02 |
| Education entries | 0–5 | 5 ✓ · 6 ✗ | PR-03 |
| Experience end vs start | end ≥ start | equal ✓ · one month before ✗ | PR-03 |
| Stored link length | ≤ 300 | 301 ✗ | PR-04 |
| Skills for completeness | partial 1–2, full 3+ | 1 · 2 · 3 | PR-06 |
| Tracker 'other' details | 1–500 | 500 ✓ · 501 ✗ | TR-02 |
| PPA days per week | 3–6 | 2 ✗ · 3 ✓ · 6 ✓ · 7 ✗ | PP-01 |
| PPA tip | 0–300 | 300 ✓ · 301 ✗ | PP-01 |
| PPA batch year | 2015–2027 | 2014 ✗ · 2028 ✗ | PP-01 |
| PPA rewards per service year | ≤ 2 | 2nd ✓ · 3rd ✗ | PP-03 |
| Admin review note | 0–500 | 500 ✓ · 501 ✗ | AD-01 |
| Employer / listing note | 5+ | 4 ✗ · 5 ✓ | AD-02, AD-03 |

Some boundaries are tested on one side only (for example PPA batch year inside values are covered by the list check). That is a deliberate time trade-off, recorded here.

---

## 5. Test cases

Full steps are in Qase (imported from `qase-core-flows-cases.csv`).

| ID | Title | Requirements | Technique | Level | Priority | Linked defect |
|---|---|---|---|---|---|---|
| PR-01 | NYSC batch year boundaries | BR-14 | BVA | UI | High | REV-01 |
| PR-02 | Skills: count and length boundaries; case-insensitive de-duplication | BR-15 | BVA, EP | UI | Medium |  |
| PR-03 | Education and experience entries: limits and date order | BR-16 | BVA, EP | UI | Medium |  |
| PR-04 | Profile links: https; domain rules; length | BR-17 | EP, BVA | UI | Medium |  |
| PR-05 | Open to employers: decision table | BR-18 | Decision table | API | High |  |
| PR-06 | Completeness score: partial credit boundaries | BR-19 | BVA | UI | Low |  |
| CP-01 | Top-up packs through Paystack test mode | BR-20 | EP, BVA | UI | High |  |
| CP-02 | Top-up with a pack that doesn't exist | BR-20 | EP | API | Medium |  |
| CP-03 | Paystack webhook signature check | BR-21 | EP | API | High |  |
| CP-04 | Passes: same tier queues; not enough CP | BR-22 | State transition, EP | UI | Medium |  |
| TR-01 | Tracker happy path: clicked to hired | BR-23 | State transition | UI | High |  |
| TR-02 | Tracker: didn't apply with a reason; details boundary | BR-23 | State transition, BVA | UI | Medium |  |
| TR-03 | Tracker: ask later and stop asking | BR-24 | EP | UI | Medium |  |
| TR-04 | Tracker: manual stage update | BR-24 | State transition | UI | Medium |  |
| EML-01 | Weekly email unsubscribe: scope and no expiry | BR-25 | EP | UI | High |  |
| EML-02 | Weekly email tracker question: answer link rules | BR-26 | State transition | UI | Medium |  |
| PP-01 | PPA report form boundaries and conditional fields | BR-27 | BVA, Decision table | UI | High | REV-01 |
| PP-02 | PPA report versions: state transitions | BR-28 | State transition | UI | High | PROD-09 |
| PP-03 | PPA rewards: first approval only; 2 per service year | BR-29 | EP, BVA | UI | High | REV-09 |
| PP-04 | PPA report needs sign-in | BR-30 | EP | API | Medium |  |
| AD-01 | Admin PPA rejection: Other needs a note; note length | BR-31 | EP, BVA | UI | Medium | REV-08 |
| AD-02 | Employer verification: state transitions and note length | BR-32 | State transition, BVA | UI | High |  |
| AD-03 | A listing goes live only when approved and the employer is verified | BR-33 | Decision table | UI | High |  |

---

## 6. Preconditions to check before running

1. **CareerPoints is switched on in staging** (`NEXT_PUBLIC_CP_ENABLED=true`). It's off by default; CP-01 to CP-04 and PP-03 need it.
2. **Paystack is in test mode** on staging; use a test card from Paystack's own documentation.
3. **Tracker timing:** the first question comes 1 hour after Apply. On staging, set the tracker's next question time to now with SQL instead of waiting. Record that in the run.
4. **Each case uses its own test accounts**, so results don't depend on order.

## 7. Open questions

1. CP-03: a replayed Paystack event must never credit twice. This is an implicit requirement not stated in the business rules; confirm how the code prevents it.
2. EML-01: what should the page show when an unsubscribe link is opened a second time?
3. TR-04: when a done tracker is moved back to an earlier stage by hand, does its status return to active?

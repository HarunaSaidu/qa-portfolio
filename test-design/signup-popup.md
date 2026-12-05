# Test design: signup and listing-popup signup

| | |
|---|---|
| **Test item** | CorperCareer graduate signup: `/get-started` (step 1 and step 2) and the signup popup on listing pages |
| **Test basis** | CorperCareer business-rules reference (built from `main` at `ae7052c`, 4 Dec 2026), updated with the fixes from the December 2026 business-rules review (`fix/review-findings`) |
| **Techniques** | Equivalence partitioning (EP), 2-value boundary value analysis (BVA) |
| **Test levels** | System (UI) and API |
| **Environment** | Staging only: separate Supabase project, email outbox (no real email is sent), Paystack test mode. Never production. |
| **Build under test** | Record the commit deployed on staging in every test run |
| **Author / date** | Haruna Mohammed, 5 December 2026 |

**Out of scope here:** the full set of instant-session refusal conditions (covered by a decision table in a separate file), sign-in through `/login`, and matching after signup.

---

## 1. Requirements (test basis)

| ID | Requirement |
|---|---|
| BR-01 | The email is trimmed and lower-cased. It must then have exactly one `@`, no spaces, text before the `@`, a dot after the `@`, and at most 254 characters. This applies to both routes, in the browser and on the server. |
| BR-02 | A **new** account on a disposable domain, or on a subdomain of one, is refused: "Please use a personal email you check — we'll send your sign-in code there." |
| BR-03 | Both routes look for an existing account **before** the disposable check. `/get-started` answers `409 account_exists`. The popup answers `alreadySubscribed: true`, sends the sign-in email ("You already have an account. We've emailed you a sign-in link…") and sets no session cookie. |
| BR-04 | Full name is required on step 1: 1–120 characters after trimming. |
| BR-05 | NYSC stage is required and must be one of six values, mapped to three stages: `final_year` and `awaiting_nysc` → `pre_nysc`; `in_camp` and `serving` → `mid_nysc`; `completed` and `exempted` → `post_nysc`. |
| BR-06 | Course is required. A course picked from the list (aliases included) sets `course_discipline`. "Other" text of 1–120 characters is stored as `field_of_study`, with `course_discipline` left NULL. The popup's server cuts the course to 120 characters. |
| BR-07 | The 18+/Terms box is required. The marketing box is optional; unticked is stored as "no". |
| BR-08 | Step 2 needs the `cc_signup` cookie: signed, valid only for signup, valid for 30 minutes, HttpOnly, SameSite=Strict, path `/api/get-started`, and cleared after step 2. Without a valid cookie: `401 no_session`. |
| BR-09 | The step 2 state is one of the 37 (36 states plus FCT) or empty. |
| BR-10 | Step 2 interests accept only the 5 known values, with duplicates removed. Any other value is refused: "Choose from the options shown." |
| BR-11 | A new popup account gets the `cc_popup` cookie: 30 minutes, HttpOnly, SameSite=Strict, path `/api/auth/popup-session`, Secure. It is cleared on first use. The instant session is given only once, and only while the account is 30 minutes old or less. |
| BR-12 | Signup routes are limited per email (6 an hour) and per IP (100 an hour). Over the limit: `429`, "Too many attempts. Try again in a few minutes.", with a `Retry-After` header. |
| BR-13 | On a 360px screen nothing covers the popup's "Create account" button or the signup confirmation. This requirement comes from production defects 8 and 10. |

---

## 2. Test data and setup

- **Email addresses:** each case uses its own new address, `qa+<case>-<run>@<test domain>`, for example `qa+su01-r1@…`. Never use a real user's address.
- **Existing account:** any seeded staging graduate.
- **Existing account on a disposable domain:** signup refuses these, so create one directly in the staging Auth project before running SU-07 and PU-04.
- **Disposable domain:** pick one from `lib/referrals/disposable-email-domains.ts` and call it `<disp>`.
  - Subdomain: `mail.<disp>`.
  - Lookalike: a domain that *contains* the name but isn't the domain or a subdomain of it. If `<disp>` is `tempbox.io`, use `mytempbox.io`.
- **Long values:** generate them in the browser console.
  - Text: `'a'.repeat(120)`.
  - A 254-character email: `'a'.repeat(64)+'@'+'b'.repeat(63)+'.'+'c'.repeat(63)+'.'+'d'.repeat(57)+'.com'`. Use `58` d's for 255 characters.
- **Values the browser blocks** (over-length text, values not in a list): send them with Postman, or edit and resend the request from DevTools.
- **Data checks:** read-only SQL against the **staging** database.
- **Rate limit:** the IP limit (100 an hour across all signup routes) can trip during a long session from one IP. If an unexpected `429` appears, rule this out before logging a bug.

---

## 3. Equivalence partitions

V = valid, I = invalid, X = valid input with a different outcome.

### Email (both routes)

| ID | Partition | Example | Expected | Covered by |
|---|---|---|---|---|
| EM-V1 | New, well-formed | `qa+su01-r1@<test domain>` | Accepted | SU-01, PU-01 |
| EM-V2 | Mixed case or surrounding spaces | `␣QA+SU02-R1@<Test Domain>␣` | Stored trimmed and lower-cased | SU-02 |
| EM-V3 | Lookalike of a disposable domain, not on the list | `x@mytempbox.io` | Accepted | SU-06 |
| EM-I1 | No `@` | `qa.example.com` | Refused | SU-04, PU-05 |
| EM-I2 | No dot after `@` | `qa@example` | Refused | SU-04, PU-05 |
| EM-I3 | Space inside | `qa su@example.com` | Refused | SU-04, PU-05 |
| EM-I4 | Two `@` | `qa@@example.com` | Refused | SU-04 |
| EM-I5 | Nothing before `@` | `@example.com` | Refused | SU-04 |
| EM-I6 | Empty | | Refused | SU-04, PU-05 |
| EM-I7 | Over 254 characters | 255 characters | Refused | SU-05 |
| EM-I8 | New account, disposable domain | `x@<disp>` | Refused (BR-02) | SU-06, PU-04 |
| EM-I9 | New account, subdomain of a disposable domain | `x@mail.<disp>` | Refused (BR-02) | SU-06 |
| EM-X1 | Existing account | seeded graduate | 409 / `alreadySubscribed` | SU-07, PU-02 |
| EM-X2 | Existing account typed in a different case | seeded address in capitals | Same as EM-X1, no duplicate | SU-07, PU-03 |
| EM-X3 | Existing account on a disposable domain | setup account | Same as EM-X1, not refused | SU-07, PU-04 |

### Full name (step 1 only)

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| NM-V1 | 1–120 characters after trimming | Accepted | SU-01, SU-08 |
| NM-I1 | Empty | Refused | SU-08 |
| NM-I2 | Spaces only | Refused | SU-08 |
| NM-I3 | Over 120 characters | Refused | SU-08 |

### NYSC stage (both routes)

These are output partitions: the six values give three stages.

| ID | Partition | Example | Expected | Covered by |
|---|---|---|---|---|
| ST-V1 | Pre-NYSC | Final year | `pre_nysc` | SU-02 |
| ST-V2 | Mid-NYSC | Serving | `mid_nysc` | SU-01, PU-01 |
| ST-V3 | Post-NYSC | Exempted | `post_nysc` | SU-03 |
| ST-I1 | None chosen | | Refused | SU-09, PU-07 |
| ST-I2 | Not in the list (API) | `graduated` | Refused | SU-09, PU-07 |

### Course (both routes)

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| CO-V1 | Listed course chosen from the list | `course_discipline` set | SU-01, PU-06 |
| CO-V2 | Listed course found by alias (`csc`) | `course_discipline` set | SU-03 |
| CO-V3 | "Other" text, 1–120 characters | `field_of_study` stored, `course_discipline` NULL | SU-02, PU-06 |
| CO-I1 | Empty | Refused | SU-09, PU-06 |
| CO-I2 | "Other" text over 120 characters (API) | Popup: stored cut to 120. Step 1: see open question 1 | PU-06 |

### Terms and marketing

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| TC-V1 | Terms ticked | Accepted | SU-01, PU-01 |
| TC-I1 | Terms unticked | Refused | SU-09, PU-07 |
| MK-V1 | Marketing unticked | Stored as "no" | SU-01 |
| MK-V2 | Marketing ticked | Stored as "yes" | SU-02 |

### Step 2 session (`cc_signup`)

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| S2-V1 | Valid cookie, under 30 minutes | Step 2 saves | SU-01, SU-11 |
| S2-I1 | No cookie | `401 no_session` | SU-10 |
| S2-I2 | Tampered cookie | `401` | SU-10 |
| S2-I3 | Token made for another purpose (`cc_popup` value sent as `cc_signup`) | `401` | SU-10 |
| S2-I4 | Cookie reused after step 2 completed | `401` | SU-10 |
| S2-I5 | Expired, over 30 minutes | `401 no_session` | SU-11 |

### Step 2 state and interests

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| SS-V1 | One of the 37 | Saved | SU-01, SU-12 |
| SS-V2 | Empty | Saved, no state | SU-12 |
| SS-I1 | Not in the list (API) | Refused | SU-12 |
| IN-V1 | Known values only | Saved | SU-01, SU-13 |
| IN-V2 | Known values with a duplicate | Saved once | SU-13 |
| IN-I1 | Unknown value (API) | Refused: "Choose from the options shown." | SU-13 |

### Popup session (`cc_popup`)

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| PS-V1 | First use, account 30 minutes old or less | Instant session | PU-01, PU-09 |
| PS-I1 | Second use of the same cookie | Refused | PU-08 |
| PS-I2 | Account over 30 minutes old | Refused | PU-09 |
| PS-X1 | Existing account | No cookie issued | PU-02 |

### Rate limit per email

| ID | Partition | Expected | Covered by |
|---|---|---|---|
| RL-V1 | 6 or fewer attempts for one email within an hour | Normal answers | SU-14, PU-10 |
| RL-I1 | 7th attempt within the hour | `429` with `Retry-After` | SU-14, PU-10 |

---

## 4. Boundary values (2-value BVA)

| Input | Range | Values tested | Covered by |
|---|---|---|---|
| Email length | up to 254 | 254 ✓ · 255 ✗ | SU-05 |
| Full name length | 1–120 | 0 ✗ · 1 ✓ · 120 ✓ · 121 ✗ | SU-08 |
| "Other" course length | 1–120 | 0 ✗ · 1 ✓ · 120 ✓ · 121 (popup: cut to 120) | SU-09, SU-02, PU-06 |
| `cc_signup` age | under 30 min | about 29 min ✓ · about 31 min ✗ | SU-11 |
| Popup account / `cc_popup` age | 30 min or less | about 29 min ✓ · about 31 min ✗ | PU-09 |
| Attempts per email per hour | up to 6 | 6 ✓ · 7 ✗ | SU-14, PU-10 |

The time boundaries are tested at about one minute either side, because they can't be hit to the second by hand. Exact-second behaviour is covered by the automated logic checks.

---

## 5. Test cases

### /get-started

**SU-01 · New graduate completes both signup steps (all valid partitions)**
- **Requirements:** BR-01, BR-04, BR-05, BR-06, BR-07, BR-08, BR-09, BR-10 · **Technique:** EP (valid) · **Level:** UI · **Priority:** High
- **Preconditions:** signed out; DevTools open on the Application and Network tabs.
- **Data:** new email; name "Amina Bello"; stage Serving; a course chosen from the list; Terms ticked; marketing unticked; step 2: state Lagos, one interest.
- **Steps:**
  1. Open `/get-started`.
  2. Fill step 1 with the data and submit.
  3. In DevTools, inspect the `cc_signup` cookie.
  4. Fill step 2 and submit.
  5. Check the cookies again.
  6. Run the SQL check for the new account.
- **Expected:**
  - Step 2 is shown.
  - `cc_signup` is HttpOnly, SameSite=Strict, with path `/api/get-started`.
  - After step 2 the cookie is cleared.
  - The database has `nysc_status = serving`, `stage = mid_nysc`, `course_discipline` set, marketing consent stored as "no", the state and the one interest saved.
  - A sign-in email for the address appears in the staging outbox.

**SU-02 · Email normalisation, pre-NYSC stage, "Other" course at 120 characters, marketing ticked**
- **Requirements:** BR-01, BR-05, BR-06, BR-07 · **Technique:** EP, BVA · **Level:** UI · **Priority:** High
- **Data:** email `␣QA+SU02-R1@<Test Domain>␣`; stage Final year; course "Other" with 120 characters; marketing ticked.
- **Steps:** complete step 1, then run the SQL check.
- **Expected:**
  - The email is stored trimmed and lower-cased.
  - `stage = pre_nysc`.
  - `field_of_study` holds all 120 characters and `course_discipline` is NULL.
  - Marketing consent is "yes".

**SU-03 · Post-NYSC stage and a course found by alias**
- **Requirements:** BR-05, BR-06 · **Technique:** EP · **Level:** UI · **Priority:** Medium
- **Data:** stage Exempted; type `csc` in the course field.
- **Steps:**
  1. Type `csc`.
  2. Clear the field and check the suggestions.
  3. Type `csc` again, choose the listed course and complete step 1.
- **Expected:**
  - `csc` shows the matching listed course, with at most 8 suggestions.
  - An empty field shows no suggestions.
  - The database has `stage = post_nysc` and `course_discipline` set.

**SU-04 · Invalid email formats are refused (data-driven)**
- **Requirements:** BR-01 · **Technique:** EP (one invalid partition per row) · **Level:** UI · **Priority:** High
- **Data (one row per run):** `qa.example.com` · `qa@example` · `qa su@example.com` · `qa@@example.com` · `@example.com` · empty.
- **Steps:** enter the row's email with all other fields valid, then submit.
- **Expected:** a field error on the email for every row. No account is created and no email is sent.

**SU-05 · Email length boundary**
- **Requirements:** BR-01 · **Technique:** BVA · **Level:** API (Postman) · **Priority:** Medium
- **Data:** 254-character and 255-character addresses (see section 2).
- **Steps:** send step 1 with each address.
- **Expected:**
  - 254 characters passes the email check.
  - 255 characters is refused with an email error.
  - If Supabase refuses the 254-character address after the app's check passed, log that as a finding.

**SU-06 · Disposable domains are refused for new accounts, lookalikes are not**
- **Requirements:** BR-02 · **Technique:** EP · **Level:** UI · **Priority:** High
- **Data (rows):** `x@<disp>` · `x@mail.<disp>` · `x@<lookalike>`.
- **Expected:**
  - Rows 1 and 2 are refused with the BR-02 message, and no account is created.
  - Row 3 is accepted.

**SU-07 · Existing account is sent to sign in, before the disposable check**
- **Requirements:** BR-01, BR-03 · **Technique:** EP · **Level:** UI and API · **Priority:** High
- **Data (rows):** a seeded graduate's email · the same email in capitals · the setup account on a disposable domain.
- **Expected:**
  - Every row gets `409 account_exists`, and the page directs the user to sign in.
  - Row 3 is **not** refused as disposable.
  - SQL shows exactly one account per address.
- **Linked defect:** review finding 6 (shared signup gate).

**SU-08 · Full name boundaries**
- **Requirements:** BR-04 · **Technique:** BVA, EP · **Level:** UI, plus API for the 121-character row · **Priority:** High
- **Data (rows):** empty · 3 spaces · "A" · 120 characters · 121 characters.
- **Steps:**
  1. Submit step 1 with each name.
  2. For the 121-character row, remove `maxLength` in DevTools or send the request with Postman.
- **Expected:**
  - Empty and spaces-only are refused.
  - "A" and 120 characters are accepted.
  - 121 characters is refused by the **server** with a name error.
- **Linked defect:** review finding 3.

**SU-09 · Missing or invalid required fields (data-driven)**
- **Requirements:** BR-05, BR-06, BR-07 · **Technique:** EP (one invalid partition per row) · **Level:** UI, plus API for the `graduated` row · **Priority:** High
- **Data (rows):** no stage · stage `graduated` (API) · empty course · Terms unticked.
- **Expected:** each row is refused with an error on that field, and no account is created.

**SU-10 · Step 2 refuses a missing, forged, reused or wrong-purpose session**
- **Requirements:** BR-08 · **Technique:** EP · **Level:** API (Postman) · **Priority:** High
- **Data (rows):** no cookie · a `cc_signup` value with one character changed · a `cc_popup` value sent as `cc_signup` · a `cc_signup` cookie from an account that already finished step 2.
- **Expected:** `401` for every row. Record the error code returned for each. No profile is changed (SQL).
- **Linked defect:** production defect 1 (forged identity at step 2). This case is its regression test.

**SU-11 · Step 2 session expiry**
- **Requirements:** BR-08 · **Technique:** BVA · **Level:** UI · **Priority:** Medium
- **Steps:**
  1. Run A: finish step 1, wait about 29 minutes, submit step 2.
  2. Run B: finish step 1, wait about 31 minutes, submit step 2.
- **Expected:** run A saves. Run B gets `401 no_session`, and the user is told to start again or sign in.

**SU-12 · Step 2 state**
- **Requirements:** BR-09 · **Technique:** EP · **Level:** UI, plus API for "Atlantis" · **Priority:** Medium
- **Data (rows):** Kano · empty · `Atlantis` (API).
- **Expected:** Kano is saved, empty saves with no state, and `Atlantis` is refused.

**SU-13 · Step 2 interests**
- **Requirements:** BR-10 · **Technique:** EP · **Level:** UI, plus API · **Priority:** High
- **Data (rows):** one known value · all 5 known values · a known value sent twice (API) · `networking` (API).
- **Expected:**
  - The first two rows are saved as sent.
  - The duplicate is saved once.
  - `networking` is refused with "Choose from the options shown."
  - Then sign in as the row 1 account and save "You and NYSC" unchanged: the save succeeds.
- **Linked defect:** review finding 4.

**SU-14 · Rate limit per email on step 1**
- **Requirements:** BR-12 · **Technique:** BVA · **Level:** API (Postman runner) · **Priority:** High
- **Data:** one new email, sent 7 times within a few minutes.
- **Expected:**
  - Attempts 1–6 get normal answers: attempt 1 creates the account, attempts 2–6 get `409 account_exists`.
  - Attempt 7 gets `429` "Too many attempts. Try again in a few minutes." with a `Retry-After` header.
- **Linked defect:** review finding 16.

### Listing popup

**PU-01 · New visitor signs up from the popup (all valid partitions), on a 360px screen**
- **Requirements:** BR-01, BR-05, BR-06, BR-07, BR-11, BR-13 · **Technique:** EP (valid) · **Level:** UI · **Priority:** High
- **Preconditions:** signed out; DevTools device toolbar set to 360px wide; cookie banner not yet dismissed.
- **Steps:**
  1. Open a listing (`/opportunities/<slug>`) and wait for the popup.
  2. Check that the cookie banner doesn't cover "Create account".
  3. Enter a new email, stage Serving, a listed course; tick Terms.
  4. Submit, then inspect the response headers and the cookies.
- **Expected:**
  - "Create account" is fully visible and clickable.
  - The response sets `cc_popup` with HttpOnly, SameSite=Strict, path `/api/auth/popup-session` and Secure.
  - The user is signed in without opening an email.
  - `cc_popup` is cleared after use.
  - The welcome email in the outbox says the link "works for 7 days, until you've used it once".
- **Linked defects:** production defects 8 and 10 (regression).

**PU-02 · Existing account at the popup**
- **Requirements:** BR-03, BR-11 · **Technique:** EP · **Level:** UI · **Priority:** High
- **Data:** a seeded graduate's email.
- **Expected:**
  - The response has `alreadySubscribed: true`.
  - The message reads "You already have an account. We've emailed you a sign-in link…".
  - A sign-in email is in the outbox.
  - No `Set-Cookie` for `cc_popup`, and the user is **not** signed in.

**PU-03 · Existing account typed with capitals and spaces**
- **Requirements:** BR-01, BR-03 · **Technique:** EP · **Level:** UI · **Priority:** Medium
- **Data:** the PU-02 address in capitals, with spaces around it.
- **Expected:** the same as PU-02, and SQL shows no second account.

**PU-04 · Disposable domains at the popup: existing vs new account**
- **Requirements:** BR-02, BR-03 · **Technique:** EP · **Level:** UI · **Priority:** High
- **Data (rows):** the setup account on a disposable domain · a new address `x@<disp>`.
- **Expected:**
  - Row 1 gets the sign-in email message from PU-02, not the disposable error.
  - Row 2 is refused with the BR-02 message.
- **Linked defect:** review finding 6.

**PU-05 · Invalid email formats at the popup**
- **Requirements:** BR-01 · **Technique:** EP · **Level:** UI · **Priority:** Medium
- **Data (rows):** `qa.example.com` · `qa@example` · `qa su@example.com` · empty.
- **Expected:** an email error on every row; no account and no email.

**PU-06 · Course at the popup: listed, "Other" boundaries, empty**
- **Requirements:** BR-06 · **Technique:** EP, BVA · **Level:** UI, plus API for 121 · **Priority:** Medium
- **Data (rows):** a listed course · "Other" with 1 character · "Other" with 120 characters · "Other" with 121 characters (API) · empty.
- **Expected:**
  - The listed course sets `course_discipline`.
  - 1 and 120 characters are stored in full with `course_discipline` NULL.
  - 121 characters is stored cut to 120 (SQL).
  - Empty is refused.

**PU-07 · Missing or invalid required fields at the popup**
- **Requirements:** BR-05, BR-07 · **Technique:** EP · **Level:** UI, plus API · **Priority:** Medium
- **Data (rows):** no stage · stage `graduated` (API) · Terms unticked.
- **Expected:** each row is refused with an error on that field, and no account is created.

**PU-08 · The popup session cookie works only once**
- **Requirements:** BR-11 · **Technique:** EP · **Level:** UI with DevTools · **Priority:** High
- **Steps:**
  1. Complete PU-01's signup.
  2. In DevTools, copy the `/api/auth/popup-session` request as fetch.
  3. Sign out, then run the copied request again from the console.
- **Expected:** the second call is refused and no session is created.

**PU-09 · Instant-session age boundary**
- **Requirements:** BR-11 · **Technique:** BVA · **Level:** UI with DevTools · **Priority:** Medium
- **Steps:**
  1. In DevTools, block requests to `/api/auth/popup-session` (request blocking).
  2. Sign up from the popup with a new email.
  3. Run A: after about 29 minutes, unblock and repeat the session request from the console.
  4. Run B: a new signup, repeated after about 31 minutes.
- **Expected:** run A creates the instant session. Run B is refused, and the user is pointed to the email link instead.

**PU-10 · Rate limit per email at the popup**
- **Requirements:** BR-12 · **Technique:** BVA · **Level:** API (Postman runner) · **Priority:** High
- **Data:** one new email, sent 7 times within a few minutes.
- **Expected:** attempts 1–6 get normal answers; attempt 7 gets `429` with `Retry-After`.
- **Linked defect:** review finding 16.

---

## 6. Traceability

| Requirement | Test cases | Linked defects |
|---|---|---|
| BR-01 Email format | SU-01, SU-02, SU-04, SU-05, SU-07, PU-01, PU-03, PU-05 | Review 7 |
| BR-02 Disposable domains | SU-06, PU-04 | |
| BR-03 Existing account first | SU-07, PU-02, PU-03, PU-04 | Review 6 |
| BR-04 Full name | SU-01, SU-08 | Review 3 |
| BR-05 NYSC stage | SU-01, SU-02, SU-03, SU-09, PU-01, PU-07 | |
| BR-06 Course | SU-01, SU-02, SU-03, SU-09, PU-01, PU-06 | |
| BR-07 Terms and marketing | SU-01, SU-02, SU-09, PU-01, PU-07 | |
| BR-08 Step 2 session | SU-01, SU-10, SU-11 | Production 1 |
| BR-09 Step 2 state | SU-01, SU-12 | |
| BR-10 Step 2 interests | SU-01, SU-13 | Review 4 |
| BR-11 Popup session | PU-01, PU-02, PU-08, PU-09 | |
| BR-12 Rate limits | SU-14, PU-10 | Review 16 |
| BR-13 360px layout | PU-01 | Production 8, 10 |

Every requirement has at least one test case.

## 7. Coverage

| Measure | Covered | Total | Coverage |
|---|---|---|---|
| Equivalence partitions | 51 | 51 | 100% |
| Boundary values (2-value) | 16 | 16 | 100%. The time boundaries are at about ±1 minute |
| Requirements | 13 | 13 | 100% |

Test cases: 24 (14 for `/get-started`, 10 for the popup). Six run entirely through the API or DevTools (SU-05, SU-10, SU-14, PU-08, PU-09, PU-10), and seven more have API rows. Every API row also goes into the Postman collection.

**Risk note:** signup has more cases than any other flow because it carries the highest risk. Two production defects (1: forged identity; 8: popup funnel blocked on 360px) and six review findings came from it.

## 8. Open questions (for the product owner)

1. Does `/get-started` step 1 also cut a "Other" course over 120 characters, or refuse it? The reference only shows the cut on the popup route. Confirm before running CO-I2 on step 1.
2. If "Other" text exactly matches a listed course (for example, typing the listed name by hand), `course_discipline` stays NULL, which weakens matching. Is that intended?
3. The popup cuts an over-long course silently instead of showing an error. Is that intended?
4. Is the per-email limit counted per route, or shared across all signup routes?

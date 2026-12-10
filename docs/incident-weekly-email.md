# Incident: the first weekly opportunity email failed for every recipient

**1 December 2026. Severity: High. Status: resolved and recovered.**

The first weekly opportunity email sent through Amazon SES failed for all **1,189** recipients. The sending user's IAM permissions didn't cover the configuration set attached to the sending domain. The job then marked the week as done, which would have stopped the email ever being retried. It was noticed by a manual check 13.5 hours later, and a fix was live about 2 hours after that. The week's email reached 1,188 of the 1,189 people between 24 hours and 5 days late, with no complaints.

Facts come from the code and git history, read-only queries on production on 9 Dec 2026, and my own account of how the failure was found. Times are Africa/Lagos.

## Impact

| | |
|---|---|
| Users affected | 1,189 recipients got no weekly email on 1 Dec |
| Recovered | 1,188 of them received the week's email between 2 and 6 Dec |
| Delay | 24 hours (first recovery send) to 5 days (last) |
| Other effect | The week and the catch-up of earlier unsent matches were marked done. Without the fix, the missed matches would never have been retried |
| Complaints | 0 |
| Hard bounces | At most 11 across all email types in the recovery period; the bounce record doesn't say which email bounced |
| Data loss or exposure | None |

## Timeline

| When | Event |
|---|---|
| 1 Dec, 08:00:07–08:01:54 | The weekly run attempts 1,189 sends. Every one fails with the same SES `AccessDeniedException`. |
| 1 Dec, ~08:02 | The run finishes and marks the week and the catch-up complete, despite 0 successful sends. |
| 1 Dec, ~21:40 | Noticed by hand: SES had been approved, but no weekly email seemed to have gone out. Admin → Emails shows 0 sent today and "Last digest sent: 3 Nov". |
| 1 Dec, ~21:57 | Cause narrowed: the 08:00 job log line shows 1,189 recipients, 0 sent, 1,189 errors. |
| 1 Dec, ~23:00 | Exact AWS error found in the per-send log. |
| 1 Dec, 22:42 | Fix committed. |
| 1 Dec, 23:39 | Fix merged to `main`. |
| 1 Dec, by 23:51:46 | Fix deployed and IAM policy corrected: a test email from the new admin "send a test to me" button succeeds through SES. |
| 1 Dec, 23:55:31 | Reset script reopens the week and the catch-up. |
| 2 Dec, 08:00 | Recovery sends start, limited by the daily cap: 150 on day one, then 300 a day. |
| 2–6 Dec | 150, 300, 300, 300 and 166 sends: 1,216 in all. 25 addresses skipped on purpose (21 known bad, 4 with a typo domain). |
| 6 Dec, 08:00:28 | Catch-up complete. |

## Detection

**By hand, 13.5 hours after the run.** On the evening of 1 Dec I checked why no weekly email seemed to have gone out after SES was approved. The admin email page showed nothing sent, the job log showed 1,189 errors, and the per-send log gave the exact AWS error.

**Why monitoring didn't catch it sooner:** the run sent Sentry only a count of errors, with no error text, so it didn't stand out as a total failure. The "matched but nothing delivered" monitor checks the day after, so it would have fired on 2 Dec. Nothing marked the run as failed or kept the week open.

## Root cause

SES checks permission against **every** resource a send uses: the sending identity, and also the configuration set when the identity has a default one. The SES console's setup wizard had created a configuration set and made it the domain's default. The IAM policy for the sending user named only the identity, so SES refused every send:

> not authorized to perform `ses:SendEmail` on resource `…:configuration-set/my-first-configuration-set`


## Contributing causes

| Cause | Effect |
|---|---|
| **The week counted as done even when sends failed.** Completion only checked that the queue was empty | 1,189 failures still produced "week complete", so the run would never retry |
| **No stop-on-failure rule.** The run went through every recipient | 1,189 failed attempts instead of stopping after the first few |
| **The daily cap counted only successful sends.** A failed send gave its place back | A failing run could keep going through the whole list |
| **No way to test a real send before the run.** | The broken permission was found by the live run instead of a test |

## Resolution and recovery

1. Corrected the IAM policy to name the configuration set as well as the identity, and recorded the policy in the runbook.
2. Deployed the code fixes below, plus a database migration for the new run-state fields.
3. Sent one real test through the production SES path with the new admin button: accepted.
4. Ran the reset script to reopen the week and the catch-up.
5. Let the capped recovery run send over the following days. The automatic pause for high bounce or complaint rates was not triggered.

## What now prevents a repeat

| Change | What it guards against |
|---|---|
| **Stop-on-failure rule:** a run stops once more than 20% of its first 20 sends fail; a run with no successful send counts as failed | A whole list failing silently |
| **A week is done only when every eligible person has a record**, sent or skipped for a stated reason | A failed week being marked complete |
| **Failure recorded and shown:** the failure time and reason are saved, and the admin email page shows it in red until a run succeeds | A failure going unnoticed |
| **The daily cap counts attempts**, so a failed send uses its place | A failing run working through the whole list |
| **"Send a test alert email to me" admin button** sends one real email through the production path and shows SES's reply | Finding a permission problem only during the live run |
| **Sentry warnings that carry the failure reason** when a run stops, plus warnings when a weekly email was due and none went out, and when bounce or complaint rates pass their limits | Slow detection, and alerts too vague to act on |
| **Reset script and read-only report** for a failed week | Slow, risky manual recovery |
| **Automated checks reproducing the 1 Dec failure** and the reset plan | The same bug coming back |
| **Runbook rule:** after any IAM change, send a test before the next run | Configuration drift |

## What went well

- Once noticed, the cause was found in about 20 minutes and the fix was live about 2 hours later, tested against a reproduction of the real error.
- The recovery followed the runbook's daily cap (150, then 300 a day), drew 0 complaints and never triggered the automatic pause.
- The fix went beyond the permission bug to the three design gaps that turned one bad setting into a silent, unrecoverable failure.

## What went poorly

- Nothing tested a real send through the production SES setup before the first live run.
- The run reported success-shaped results (week complete) for a total failure.
- Detection depended on me checking by hand, 13.5 hours after the run. The alert that existed carried no error text, and the delivery monitor only checks the next day.
- The fix-deploy time wasn't written down at the time; it comes from data in the database.

## Follow-up actions

| Action | Status |
|---|---|
| Test send through production SES before every change to the email set-up | In the runbook |
| Record incident detection, fix-deploy and recovery times as they happen | New practice |
| Investigate the week of 8 Dec: marked complete with no sends recorded, found during post-release data checks on 9 Dec. Confirm whether the weekly email was intentionally paused, or whether a week is again being marked done without sends | Open |

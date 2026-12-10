# Incident: an old deployment woke up and cancelled a week's emails

**8 December 2026. Severity: Critical. Status: contained.**

CorperCareer moved from Vercel to AWS in early November. The old Vercel project was paused because it had hit its plan limits, not shut down. On 7 December, Vercel unpaused it automatically after a month. The deployment from 7 November came back with **live production database keys** and its **old scheduled jobs**. At 01:13 UTC on 8 December, one of those jobs ran under the old configuration, where the weekly alert email was switched off. It marked all **5,954** waiting matches as skipped. When the AWS server ran that morning's weekly email, it found nothing left to send and closed the week. **No one received the 8 December weekly email.**

The problem was found on 9 December by my own post-release data checks, not by monitoring. The old deployment was taken down the same day.

Times are Africa/Lagos unless marked UTC.

## Impact

| | |
|---|---|
| Users affected | Every user due the 8 December weekly email; none was sent |
| Matches affected | 5,954 marked skipped by the old job |
| Other exposure | From 7 to 9 December, the old deployment's public `*.vercel.app` address served November code with live keys. That code predated several fixes, including the signup and sign-in rate limits |
| Data loss | None known; matches were marked skipped, not deleted |
| Missed-week recovery | *to confirm* |

## Timeline

| When | Event |
|---|---|
| Early Nov 2026 | Production moves from Vercel to AWS. The Vercel project, out of plan limits, is paused rather than deleted; its environment still holds live keys |
| 7 Dec 2026 | Vercel unpauses the project a month after it hit its limit. The 7 November deployment and its scheduled jobs are running again |
| 8 Dec, 02:13 (01:13 UTC) | An old job runs with alert email off and marks 5,954 waiting matches as skipped |
| 8 Dec, 08:00 | The AWS weekly email run finds nothing to send and closes the week with 0 sends. No alert fires |
| 9 Dec, ~11:45 | Post-release data checks show week 2026-12-08 closed with 0 sends and thousands of matches skipped |
| 9 Dec, afternoon | Cause traced to the unpaused Vercel deployment |
| 9 Dec, by 15:40 | Old deployment taken down; its keys and anything still pointing at it dealt with |

## Detection

**Found by a person, about 27 hours after the job ran.** While gathering facts for a release report, a read-only check of live data showed the week marked complete with no sends recorded. Sentry stayed quiet throughout:
- the old job's writes looked like normal application activity;
- the AWS run closed an empty week, which the completion rule allows: every eligible match had a recorded reason, so nothing counted as failed;
- the check that warns when a weekly email was due and none went out did not fire.

## Root cause

**A platform migration that didn't decommission the old platform.** The Vercel project was left paused with its environment intact: live database keys and scheduled jobs. A pause is temporary, and Vercel lifted it automatically after a month. Nothing in the migration checklist required deleting the old deployment or rotating the keys it held.

## Contributing causes

| Cause | Effect |
|---|---|
| **Keys not rotated after the move.** The production database keys used in November were still valid | The old code could write to live data |
| **Jobs don't check which platform they're on.** Any deployment holding the keys could run them | Two schedulers acted on the same data |
| **Skipping is permanent.** Old code marked matches skipped whenever alert email was off | One run removed the whole week's emails |
| **An empty week closes silently.** A week with 0 sends and thousands of skipped matches counts as complete | No alert, no admin warning |

## Containment

1. Took the old Vercel deployment and its scheduled jobs down (9 Dec).
2. Dealt with the keys the old project held, and with anything still configured to point at it. *to confirm: which keys were rotated, and when.*

## Follow-up actions

| Action | Guards against |
|---|---|
| Add "delete the old deployment and rotate every key it held" to the migration checklist | A retired platform coming back |
| Jobs refuse to run unless they are on the active platform (a deployment-identity check) | Any stray copy acting on live data |
| Alert when a week closes with 0 sends while matches were waiting, or when more than a set share of matches is skipped in one run | Silent loss of a week's email |
| Find out why the "due but none went out" warning didn't fire, and fix it | The same blind spot as on 1 Dec |
| Keep the post-release live data checks as a routine | Problems only a data check can see |

## Lessons

- **"Paused" is not "decommissioned".** Anything that still holds live keys is part of production until it's deleted and its keys are revoked.
- **The second incident in a week had the same shape as the first:** a run that produced nothing, recorded as success. The 1 December fixes made a failed send loud; this one shows that a send that never happens has to be loud too.
- **Read-only data checks earn their keep.** This was found by a check written for a release report, not by the alerting.

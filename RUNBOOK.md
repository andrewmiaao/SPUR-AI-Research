# RUNBOOK: Brooklyn Community Kitchen agent runs

> **Status:** Draft, 2026-11-27 (backlog T-049, T-050). Covers the shift-response emails (Tuesday sign-up email, waitlist notices, Friday confirmation), withdrawals by reply and promotions. Donations are not written yet.
> **Where it runs:** the owner's NYU school Google account (owner decision 2026-11-27). The workbook is "BCK operator workbook (M2 test, fictional data)" in the Drive folder "BCK M2 test build - fictional data only". Its ID is in the scheduled runs' prompts, not here.
> **Email wording:** the workbook's "Email templates" tab. All four emails use the owner's wording (2026-11-27 and 2026-11-28); the template notes list the small changes Claude made for the owner to check. Test mode is on until the owner turns it off.

## 1. When the agent runs

All times are US Eastern and follow daylight saving. Cloud routines are set in UTC, so each one fires at both possible UTC hours, and the agent does the work only at the run whose Eastern time matches (section 3, step 1). The other firing exits without writing anything.

| Eastern time | Job | Owner decision |
| --- | --- | --- |
| Tuesday 2:30 p.m. | Tuesday sign-up email (FR-06) | Spec §8 |
| Tuesday to Thursday, 9:00 a.m. and 6:00 p.m. | Waitlist notices (FR-19) | 2026-11-27: twice a day, Tuesday to Thursday |
| Friday 9:00 a.m. | Replies and promotions, waitlist notices still owed, then the Friday confirmation (FR-07) | Spec §8 |
| Friday 6:00 p.m. | Replies and promotions only | 2026-11-27 (withdrawals by reply; uses a firing the routine already had) |

Every run that does work first checks replies (withdrawals) and promotions.

| Routine | Cron (UTC) | Fires at, Eastern |
| --- | --- | --- |
| BCK Tuesday sign-up email | `30 18,19 * * 2` | 1:30 or 2:30 p.m. (EST); 2:30 or 3:30 p.m. (EDT) |
| BCK shift-response emails | `0 13,14,22,23 * * 2-5` | 8:00/9:00 a.m. and 5:00/6:00 p.m. (EST); 9:00/10:00 a.m. and 6:00/7:00 p.m. (EDT) |

## 2. What the agent reads and writes

| Tab | Read | Write |
| --- | --- | --- |
| Email setup | Test mode, test recipients, test limit, form link, video link, kitchen name and address | Never |
| Email templates | Subject, body and Approved for each type | Never |
| Status | Every response's status, week, shift and role, waitlist position, name and email | Never (formulas) |
| Schedule | The week's tasks and the Ready column | Never |
| Volunteers (fictional) | Recipient list for the Tuesday email (stands in for the master profile tab until T-018) | Never |
| Email log | Earlier sends, to avoid sending twice | One row per email attempted |
| Settings | B8 (week shown on Summary) | B8, on the Tuesday run only |
| Withdrawals | Recorded withdrawals | One row per clear cancellation reply |
| Gmail | Only replies found by the search in "Job: replies" | Sends; labels handled replies `BCK-processed`; outside test mode, creates promotion drafts |
| Run log | | One row per run that did work |

## 3. Procedure (the scheduled runs follow this exactly)

1. **Check the time.** Get the current time in `America/New_York`. Choose the job from section 1 if the time is within 20 minutes after a listed time. Otherwise stop: write nothing and send nothing.
2. **Read the settings and the log.** Read Email setup, Email templates, Email log, and Status rows 2 to 501 (stop at the first empty timestamp). If any of these can't be read, write a Run log row with result "failed", send nothing, and stop.
3. **Work out the week.** The target week is the coming Saturday (Tuesday + 4 days, Friday + 1 day), written like the Status tab's week (for example `Sat 12/5/2026`).
4. **Never send the same email twice.** An email is already done if the Email log has a row with the same type, week and volunteer email (plus the same response timestamp for waitlist notices and confirmations) whose Result begins `sent`. A row whose Result is `failed` is not retried automatically: list it under "needs an operator" (OQ-12 is open).
5. **Build each email** from its template, replacing `{first_name}` (first word of the name), `{week}` (for example "December 5"), `{shift}`, `{waitlist_position}`, `{form_link}`, `{video_link}`, `{close_time}` (for example "Thursday, December 3 at 6:00 p.m."), `{kitchen_name}` and `{kitchen_address}`. Plain text only.
6. **Test mode or real.**
   - Test mode TRUE: send to the test recipients only, never to the volunteer address. Start the subject with `[TEST] `, or `[TEST - wording not approved] ` if the template isn't approved. Add a last line to the body: "Test mode: this would have gone to {volunteer email}." After the test limit is reached in a run, log further emails as `not sent (test limit)`.
   - Test mode FALSE: send only if the template's Approved is `Yes`; otherwise log `held: wording not approved` and list it under "needs an operator".
7. **Send, then log.** Send with Gmail. Write the Email log row only after the send call returns: Result `sent` (or `sent (test)`) with the Gmail message ID, or `failed` with the error. Never write `sent` before the call returns (T-047a lesson).
8. **Write one Run log row**: run time, job, what it checked, what it changed, the counts sent, held, not sent and failed, and anything for an operator. Result is "completed", "completed with issues" or "failed"; failures are listed, never reported as done.

### Job: replies (withdrawals)

Volunteers withdraw by replying to their confirmation or waitlist email (owner decision 2026-11-27, OQ-05). Search Gmail only for replies in the threads of the agent's own sign-up emails (owner decision 2026-11-27; all of the kitchen's own inbox may be read only if that account becomes available): `subject:("Confirmed: Your Saturday Volunteer Shift" OR "Waitlist Update: Saturday Shift" OR "a spot opened for your Saturday shift") -from:me -label:BCK-processed newer_than:14d`. No other email is opened. For each reply: match its thread to the Email log row with that Gmail message ID; check the sender is that volunteer (in test mode, one of the test recipients); if the reply clearly cancels, add a Withdrawals row (week, volunteer email, response timestamp, reply message ID, sender, short note; never the message text). Anything else is flagged for an operator. Label every handled reply `BCK-processed`, and never reply automatically. The Status formulas then mark the request `withdrawn`, which frees its place.

### Job: promotions

A promotion is due when a request for the target week is now `active` but was earlier sent a waitlist notice, and no promotion has been sent or drafted. Promotions go out only after an operator approves them (owner decision 2026-11-27, OQ-21), so the agent never sends one: it saves a Gmail draft from the owner's promotion wording (to the test recipients in test mode, otherwise to the volunteer) and logs it as `awaiting approval`. An operator reviews and sends the draft from Gmail's Drafts folder. Which waitlisted request moves up when a block place opens is OQ-22. A reply confirming attendance is noted in the Run log, not flagged.

### Job: waitlist notices

For every Status row whose status is `waitlisted` and whose week is the target week or later, send the "waitlist notice" template unless step 4 says it's done.

### Job: Friday confirmation

First do the waitlist-notice job. Then check that the target week's sign-ups have closed (Status column H is in the past). If they haven't, hold and flag. For every Status row whose status is `active` and whose week is the target week, send the "signup confirmation" template unless step 4 says it's done. If there are no active rows, send nothing and say so in the Run log.

### Job: Tuesday sign-up email

The form link in this email is pre-filled with the week's date: the form link + `?usp=pp_url&entry.<Form date field ID>=Saturday,+December+5` (Email setup row 10). The form's "Shift date" question then shows that Saturday. No connector can edit the form itself, so this is how the date changes each week (owner decision 2026-11-28). The Summary tab counts responses whose date differs from their week.

1. Set Settings B8 to the target Saturday.
2. Hold the whole batch, log one `held` row with the reason and flag it, if any of these is true: the video link is blank (FR-11); the Schedule has no task for the target week or any of its tasks has Ready not TRUE; the form link is blank; the recipient list is empty or can't be read.
3. If not held and step 4 shows no `sent` row for this week's sign-up email, send one email with every volunteer address in BCC (test mode: to the test recipients only, with the count of volunteers it would have gone to). Log one row with the recipient count in the Note.

## 4. Doing it by hand

If the agent can't run, an operator can do the same from the workbook: filter Status by week and status, copy the template from Email templates, send from the NYU Gmail account, and add an Email log row for each email. The form is opened and closed by hand (no connector can do it).

## 5. Not covered yet

Replies sent from the NYU account itself are skipped by `-from:me`, so test cancellations must be sent from the personal test address. Withdrawals sent as new emails rather than replies are not picked up. Promotion order (OQ-22) and approval (OQ-21) remain open. Notices for duplicate and late responses (OQ-21), failed-send retries (OQ-12), the summary tab's overdue-run warning (T-050), and checking the NYU account's sending limits (T-048).

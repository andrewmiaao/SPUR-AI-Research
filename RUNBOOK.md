# RUNBOOK: Brooklyn Community Kitchen agent runs

> **Status:** Draft, 2026-11-27, updated 2026-12-01 (backlog T-049, T-050). Covers the shift-response emails (Wednesday sign-up email, waitlist notices, Friday confirmation), withdrawals by reply and promotions, and since 2026-12-01 Zeffy donations and expense checks (section 6).
> **Schedule change, owner decision 2026-12-01:** the sign-up email moved from Tuesday to Wednesday (same 2:30 p.m.), sign-ups close Friday 6:00 p.m. instead of Thursday, and confirmations go Friday at about 6:30 p.m. instead of 9:00 a.m. The same day the workbook's 12 tabs were consolidated into 7 (section 2).
> **Change pending, owner decisions 2026-12-02 (not yet built; the procedure below is still the old one):** sign-ups never close; an hourly run all week sends each new sign-up its confirmation or waitlist notice; the week rolls over for new sign-ups every Saturday at 1:00 p.m., and the week's responses (with attendance), withdrawals and email-log rows are archived and then cleared after the shift (Sunday evening suggested; owner decision 2026-12-04); tasks, times and caps are fixed. Backlog T-053 to T-055.
> **Where it runs:** the owner's NYU school Google account (owner decision 2026-11-27). The workbook is "BCK operator workbook (M2 test, fictional data)" in the Drive folder "BCK M2 test build - fictional data only". Its ID is in the scheduled runs' prompts, not here.
> **Email wording:** the email templates on the workbook's Setup tab (rows 56 to 63). All four emails use the owner's wording (2026-11-27 and 2026-11-28); the template notes list the small changes Claude made for the owner to check. Test mode is on until the owner turns it off.

## 1. When the agent runs

All times are US Eastern and follow daylight saving. Cloud routines are set in UTC, so each one fires at both possible UTC hours, and the agent does the work only at the run whose Eastern time matches (section 3, step 1). The other firing exits without writing anything.

| Eastern time | Job | Owner decision |
| --- | --- | --- |
| Wednesday 2:30 p.m. | Wednesday sign-up email (FR-06) | 2026-12-01 (was Tuesday) |
| Wednesday and Thursday, 9:00 a.m. and 6:00 p.m.; Friday 9:00 a.m. | Waitlist notices (FR-19) | 2026-11-27 twice a day; moved one day later on 2026-12-01 |
| Friday 6:30 p.m. | Replies and promotions, waitlist notices still owed, then the Friday confirmation (FR-07), after the 6:00 p.m. close | 2026-12-01 (was Friday 9:00 a.m.) |

Every run that does work first checks replies (withdrawals) and promotions, and ends with Zeffy donations and expense checks (section 6).

| Routine | Cron (UTC) | Fires at, Eastern |
| --- | --- | --- |
| BCK Wednesday sign-up email | `30 18,19 * * 3` | 1:30 or 2:30 p.m. (EST); 2:30 or 3:30 p.m. (EDT) |
| BCK shift-response emails | `0 13,14,22,23 * * 3-5` | 8:00/9:00 a.m. and 5:00/6:00 p.m. (EST); 9:00/10:00 a.m. and 6:00/7:00 p.m. (EDT). The Friday 6:00 p.m. firing has no job and exits. |
| BCK Friday confirmations | `30 22,23 * * 5` | 5:30 or 6:30 p.m. (EST); 6:30 or 7:30 p.m. (EDT). A separate routine because routines can't fire less than an hour apart. |

All three routines share one prompt, so any of them can do any job at its time. The cloud scheduler has started runs up to about 15 minutes late, which still falls inside the 20-minute window in section 3, step 1.

## 2. What the agent reads and writes

The workbook has 7 visible tabs since 2026-12-01: Summary, Status, Volunteers (fictional), Setup, Logs, Finance and Expenses (the expense form's responses). 'Saturday Shifts' (sign-up form responses) is visible again since 2026-12-04 so operators can mark attendance in its column I. Two are hidden because operators don't need them day to day: Withdrawals, and 'Expenses placeholder (fictional)' (the 5 test rows used to check the Finance formulas, kept for reference). The tabs it replaced: Read me (now notes on Summary, column I), Settings, Schedule, Email setup and Email templates (now Setup), Run log and Email log (now Logs).

| Where | Read | Write |
| --- | --- | --- |
| Setup A1:D40 | Block caps, sign-ups close (B6 = days before Saturday, 1 = Friday; B7 = time), the form choice table | B8 (week shown on Summary), on the Wednesday run only |
| Setup A44:C53 (email setup) | Test mode, test recipients, test limit, form link, kitchen name and address, form date field (the video link in row 49 is no longer used) | Never |
| Setup A57:F63 (email templates) | Subject, body and Approved for each type | Never |
| Setup H:N (schedule) | The week's tasks and the Ready column (M) | Never |
| Status | Every response's status, week, shift and role, waitlist position, name and email | Never (formulas) |
| Volunteers (fictional) | Recipient list for the Wednesday email (stands in for the master profile tab until T-018) | Never |
| Logs H:S (email log) | Earlier sends, to avoid sending twice | One row per email attempted, in the first empty row (never "append", because the run log shares the tab) |
| Logs A:F (run log) | | One row per run that did work, in the first empty row |
| 'Saturday Shifts' column I (Attendance) | Nothing | Never: operators mark it after the shift (FR-20). The weekly reset (T-055) copies it with each response |
| Withdrawals (hidden) | Recorded withdrawals | One row per clear cancellation reply |
| Setup A66:C91 (finance setup) | Categories and monthly budgets, Zeffy feed verified (B88) | Never |
| Finance A1:H40 (report) | Check counts (rows 26 and 29 to 32) | Never (formulas) |
| Finance K:R (donation ledger) | Zeffy references already recorded | One row per new Zeffy donation, in the first empty row |
| Expenses | Rows behind any non-zero check | Never |
| Gmail | Only messages found by the searches in "Job: replies" and "Job: donations" | Sends; labels handled replies `BCK-processed`; outside test mode, creates promotion drafts |

## 3. Procedure (the scheduled runs follow this exactly)

1. **Check the time.** Get the current time in `America/New_York`. Choose the job from section 1 if the time is within 20 minutes after a listed time. Otherwise stop: write nothing and send nothing.
2. **Read the settings and the log.** Read the email setup, email templates and email log, and Status rows 2 to 501 (stop at the first empty timestamp). If any of these can't be read, write a Run log row with result "failed", send nothing, and stop.
3. **Work out the week.** The target week is the coming Saturday (Wednesday + 3 days, Friday + 1 day), written like the Status tab's week (for example `Sat 12/5/2026`).
4. **Never send the same email twice.** An email is already done if the Email log has a row with the same type, week and volunteer email (plus the same response timestamp for waitlist notices and confirmations) whose Result begins `sent`. A row whose Result is `failed` is not retried automatically: list it under "needs an operator" (OQ-12 is open).
5. **Build each email** from its template, replacing `{first_name}` (first word of the name), `{week}` (for example "December 5"), `{shift}`, `{waitlist_position}`, `{form_link}`, `{close_time}` (for example "Friday, December 4 at 6:00 p.m."), `{kitchen_name}` and `{kitchen_address}`. Plain text only.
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

Runs at 6:30 p.m., after the 6:00 p.m. close. First do the waitlist-notice job. Then check that the target week's sign-ups have closed (Status column H is in the past). If they haven't, hold and flag. For every Status row whose status is `active` and whose week is the target week, send the "signup confirmation" template unless step 4 says it's done. If there are no active rows, send nothing and say so in the Run log.

### Job: Wednesday sign-up email

Since 2026-12-02 the email (owner's wording, shortened by the owner) has the form link, one waitlist sentence and the close time; there is no "Quick Details" list and no conduct video link, so a blank video link no longer holds the batch.

The form link in this email is pre-filled with the week's date: the form link + `?usp=pp_url&entry.<Form date field ID>=Saturday,+December+5` (email setup row 53). The form's "Shift date" question then shows that Saturday. No connector can edit the form itself, so this is how the date changes each week (owner decision 2026-11-28). The Summary tab counts responses whose date differs from their week.

1. Set Setup B8 to the target Saturday.
2. Hold the whole batch, log one `held` row with the reason and flag it, if any of these is true: the schedule (Setup H:N) has no task for the target week or any of its tasks has Ready not TRUE; the form link is blank; the recipient list is empty or can't be read.
3. If not held and step 4 shows no `sent` row for this week's sign-up email, send one email with every volunteer address in BCC (test mode: to the test recipients only, with the count of volunteers it would have gone to). Log one row with the recipient count in the Note.

## 4. Doing it by hand

If the agent can't run, an operator can do the same from the workbook: filter Status by week and status, copy the template from the Setup tab, send from the NYU Gmail account, and add an email log row (Logs H:S) for each email. To see the hidden tabs, use View > Hidden sheets. The form is opened and closed by hand (no connector can do it).

## 4a. Board chat snapshot (owner decision 2026-12-04)

The board's chat page ("Ask the kitchen assistant", T-056) has no Google access. It answers from a snapshot that the owner's account writes into the page's data store, one document per section under `snapshot/`: `summary`, `status`, `volunteers`, `logs`, `finance`, `expenses`, `links`, and `meta` (field `takenAt`, which the page shows as "Workbook data as of …"). Each section document has `takenAt`, `source` and `text` (tab-separated rows). Leave out the test-recipient addresses on Setup and the submitter email column on Expenses. Write `meta` last, after every section succeeded; if any section fails, leave `meta` unchanged so the page keeps showing the older time rather than a mixed snapshot as new. Every write needs the document's current version. A scheduled cloud routine can write these documents: on 2026-12-04 a one-time routine wrote, read back and deleted a test document with the built-in ArtifactData tool (`set`, `get`, `delete`, each with the page's URL, `collection` and `doc_id`; the first write needed one identical retry after an auto-mode classifier notice, so the run must retry once and log a second refusal as a failure). How often it is refreshed is not decided (T-056).

## 5. Not covered yet

Reimbursement tracking for operators who paid personally (the Finance tab only shows the month's total owed). Approval of expenses. Zeffy donations are recorded only Wednesday to Friday, when the routines run.

Replies sent from the NYU account itself are skipped by `-from:me`, so test cancellations must be sent from the personal test address. Withdrawals sent as new emails rather than replies are not picked up. Promotion order (OQ-22) and approval (OQ-21) remain open. Notices for duplicate and late responses (OQ-21), failed-send retries (OQ-12), the summary tab's overdue-run warning (T-050), and checking the NYU account's sending limits (T-048).

## 6. Accounting: expenses, budgets and Zeffy donations (owner decisions 2026-12-01)

**Operators:** set each category's monthly budget on Setup (rows 68 to 85; blank means no budget, and the report leaves that category's budget columns blank, never $0; the total row's budget figures count only categories with a budget). Pick the month in Finance B2. To add a category, add it on Setup *and* as a choice on the expense form, with exactly the same text.

### Job: donations (every run)

Search Gmail for `from:zeffy.com -label:BCK-zeffy-done newer_than:30d`. Zeffy's account, welcome and marketing emails are labelled `BCK-zeffy-done` and skipped. For each donation notice, record amount, date, donor name, donor email and Zeffy's reference in the ledger (Finance K:R), skipping a reference that is already there. A notice whose amount, date or reference can't be read clearly is labelled `BCK-zeffy-review` and flagged, never guessed. No operator identity is stored, and the agent never emails a donor.

**Not yet verified (T-027):** no donation has arrived at the NYU account yet, so the format of Zeffy's donation email is unknown. Until an operator compares the first recorded row with the Zeffy dashboard and sets Setup B88 to TRUE, the Finance tab shows donations as "not connected". It never shows $0. Check that Zeffy is set to email the organization for each new donation. **Fallback:** an operator exports payments from the Zeffy dashboard as CSV into a Drive folder (its ID goes in Setup B90) and asks the agent in a session to import it. The scheduled runs have no Drive connection.

### Job: expense checks (every run)

Read the check counts on the Finance tab: spending under a category not on the list (B26), no receipt (B29), possible duplicates (B30), dated in the future (B31), zero or negative (B32). Report the counts in the run log, and list the rows behind any count above 0 for an operator. The agent never edits expenses.

### The expense form (built 2026-12-01)

"BCK expense form (M2 test, fictional data)" in the Drive folder "BCK M2 test build - fictional data only"; its link is in Setup B87. It is linked to the workbook, and its response tab is named `Expenses` (the Finance formulas find it by that name, so don't rename it). Open to anyone with the link since 2026-12-01 (owner decision; the sign-up form's test copy was opened the same day). Respondents still have to sign in with a Google account because of the receipt upload, and each row records their email; editing the form stays owner-only. Tested 2026-12-01 with one fictional $1.00 'Food & groceries' expense (no receipt): it arrived as Expenses row 2 and in the Finance totals. Settings: verified email addresses collected (Google sign-in is required anyway because of the upload), editing after submit off. The questions follow the Expenses columns C to I, in this order:

1. Date of expense (date, required)
2. Amount (USD) (short answer, number greater than 0, required)
3. Vendor or payee (short answer, required)
4. Category (dropdown: the 8 categories on Setup, exact text, required)
5. What was it for? (short answer, required)
6. How was it paid? (multiple choice: Kitchen card; Kitchen bank transfer; Operator paid personally (reimburse me); Cash; required)
7. Receipt (file upload, 1 file, images or PDF, up to 10 MB; optional, missing receipts are flagged)

**Receipts:** optional on the form. Uploaded files are saved, untouched, in the Drive folder "BCK expense form (M2 test, fictional data) (File responses)", next to the form in the BCK test folder. The Expenses row holds a link to the file (column I). Deleting a response row does not delete the file, and the form keeps saving to that folder even if it is moved. An expense without a receipt is still recorded and counted in the "no receipt" check, so an operator can add one later by uploading it to that folder and pasting its link into column I.

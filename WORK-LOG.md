# Project Work Log

> Record actual project work time reported by the project owner. This is a lightweight
> manual log, not an automatic activity tracker or a timesheet for employment/payroll.
> Planning, coding, meetings, research, and project administration count if the owner
> chooses to report them as project work. Do not infer time from chat activity.

**Reporting week:** Monday–Sunday  
**Initial planning range:** 7–12 hours/week (flexible; recalibrate from actuals)  
**Tracking starts:** 2026-11-03

## Current week: 2026-11-02 to 2026-11-08

Time worked earlier this week, if any, has not yet been reported. Actual hours are
**unknown, not zero**.

| Date | Milestone / task | Actual time | Notes |
| --- | --- | ---: | --- |

**Week total:** Pending reported entries  
**Schedule adjustment:** Pending end-of-week review

## Previous weeks

| Week (Mon–Sun) | Actual project hours | Outcomes / notes | Schedule adjustment |
| --- | ---: | --- | --- |

## Verification records

| Date | Task | What was verified | By whom | Not recorded |
| --- | --- | --- | --- | --- |
| 2026-11-13 | T-004 (M0) | <https://andrewmiaao.github.io/SPUR-AI-Research/kitchen/> returned HTTP 200 and served the kitchen page; the site root still served the SPUR landing page. | Automated request | — |
| 2026-11-13 | T-004 (M0) | The `/kitchen/` URL loads on a real desktop and a real phone. | Project owner (reported) | Reported the same day: Google Chrome on desktop and Safari on phone; readable without horizontal scrolling on both. Device models not reported. |
| 2026-11-16 | T-005d (M1) | At <https://andrewmiaao.github.io/SPUR-AI-Research/kitchen/demo/>: active, waitlisted and second-request-rejected states from a clean load; reload starts clean; no network request after the page loaded; live source has no name, email or phone number and matches `main`. | Claude, in the Claude desktop app's built-in browser | Layout at phone width (the browser pane was not visible during the run). |
| 2026-11-16 | T-005d (M1) | All three states work at the production URL in Safari on iPhone. | Project owner (reported) | iPhone model. The owner's desktop run is the T-009 walkthrough below (Google Chrome on a Mac). |
| 2026-11-20 | T-047a (M2) | Owner reported both test emails arrived in the correct inboxes. On the owner's NYU school Google account, with fictional data in a new test folder: Drive created a folder, spreadsheet and blank form; Sheets wrote values and formulas, and the status formulas gave active, waitlisted, rejected duplicate, late and withdrawn-with-promotion as expected; Gmail sent one test email (BCC to the owner's two test addresses) and confirmed it in sent mail. Forms editing and Gmail scheduled send are not available through the connectors. Details in PLAN.md §8. | Claude, through the Google Drive, Sheets and Gmail connectors; owner confirmed delivery | The kitchen's account (T-047b). |
| 2026-11-20 | T-047a (M2) | A one-time cloud scheduled run, with no computer involved, used the Google Sheets, Drive and Gmail connections on the owner's NYU account: it wrote and read a 'Run log' row, read the Summary tab and the test folder, and sent one test email BCC to the owner's two test addresses. | Claude, from the run log, the workbook and Gmail sent mail; owner confirmed the cloud-run email arrived in both inboxes | The kitchen's account (T-047b). |
| 2026-11-20 | T-047a (M2) | The existing Saturday Shift Claim Form on the owner's NYU account can be filled in by people outside NYU. | Project owner (reported) | Which browser or account was used for the check. |
| 2026-11-20 | M2 test build (T-012, T-014, T-015, T-043; owner's NYU account) | In a new folder "BCK M2 test build - fictional data only": an operator workbook with Summary, Schedule, Settings, Test responses, Status and Run log tabs, time zone `America/New_York`. With 14 fictional responses and the real block caps (7 and 9), Status gave: 7:30 a.m. block 7 active and 2 waitlisted in timestamp order; 11:00 a.m. block 2 active; a second response from the same email in the same week (different case and spaces) a rejected duplicate; a response at Thu 6:05 p.m. late; a response the next week active for that week. Summary counts matched; switching the shown week to one with no tasks showed "No tasks entered for this week"; an empty run log showed "No run recorded". A blank form was created; its questions and settings need the owner (no Forms connector). | Claude, through the Google Drive and Sheets connectors | The form, its link to the workbook and real form timestamps; the kitchen's account (T-047b). These tasks are not done: this is a test build, by owner decision on 2026-11-20. The "Test responses" tab and the two-block-only design were later replaced (row of 2026-11-27). |
| 2026-11-27 | M2 test build, sign-up form (T-013, T-014, T-015; owner's NYU account) | The owner edited a copy of the Saturday Shift Claim Form and linked it to the test workbook's "Saturday Shifts" tab. Claude published the copy with responders limited to NYU accounts (it was unpublished; typed email, no response copies), read the exact choice texts from the live form and entered the seven choices in Settings with the owner's blocks and role caps (block caps 10 and 12, owner decision 2026-11-27). Claude submitted 16 fictional responses (example.com addresses) through the live form. With the closing rule temporarily moved past Saturday so they counted for Sat 11/28: Pickups 2 active and the 3rd waitlisted at position 1 (role cap); Soup Prep 4 active; Tray Reheating 4 active and the 5th waitlisted at position 1 (7:30 a.m. block cap of 10 reached with role room left); 11:00 a.m. Meal Serving and Front of House active; a second response from an email already used that week rejected as a duplicate, including one in different letter case. With the Thursday 6:00 p.m. closing restored, all 16 showed late and none counted toward a cap. Two Summary faults found and fixed: the missing-responses check read -16 because form inserts moved its range (now a whole-column reference), and role "Places left" ignored a full block (now the smaller of role and block places left). | Claude, through the built-in browser and the Google Sheets connector | The 11:00 a.m. block cap, out-of-order timestamps and a response for a following week were not exercised with live submissions. The original form accepts people outside NYU (2026-11-20 row) but this copy is NYU-only, so the public-access path is untested. The kitchen's account (T-047b). These tasks are not done: test build. |
| 2026-11-27 | Shift-response emails and their schedule (T-049, T-050; owner's NYU account) | Owner decisions: the kitchen's Google account is dropped and the NYU account sends volunteer email; waitlist checks twice a day (9:00 a.m. and 6:00 p.m. Eastern, Tuesday to Thursday); test emails go to the owner's two addresses. Claude added Email setup (test mode on, test limit 3 per run), Email templates (three drafts, not approved), Email log and a fictional volunteer list to the workbook, and wrote RUNBOOK.md. A hand run of the Friday job, with the closing time temporarily set to Fri 11/27 11:45 a.m., sent 2 waitlist notices and 1 confirmation to the test addresses (Gmail message IDs in the Email log) and logged the other 11 confirmations as not sent because of the test limit; a repeat run sent nothing; the Tuesday job held the sign-up email because the compliance video link is blank. Two cloud routines were created on the owner's Claude account with the Google Sheets and Gmail connectors: 'BCK shift-response emails' (`0 13,14,22,23 * * 2-5` UTC) and 'BCK Tuesday sign-up email' (`30 18,19 * * 2` UTC); each does work only at the matching Eastern time. | Claude, through the Gmail and Google Sheets connectors and the routines API | Owner has not confirmed the 3 test emails arrived. No scheduled run has fired yet (first: Tue 12/1). Email wording, the compliance video link and the withdrawal address are not decided (OQ-05, OQ-06). |
| 2026-11-27 | Owner's email wording and withdrawals by reply (T-022, T-025, T-026) | The owner supplied the confirmation and waitlist wording and decided volunteers withdraw by replying (OQ-05). Claude loaded the wording into Email templates (marked approved), drafted a promotion email (not approved), added a Withdrawals tab and a `withdrawn` status. A test withdrawal row for Test Volunteer 02 marked that request withdrawn and moved the waitlisted Test Volunteer 03 to active; the row was then removed. Both routines now check replies and promotions on every working run and also on Friday at 6:00 p.m. One test confirmation in the owner's wording was sent to the test addresses (Gmail message ID in the Email log). | Claude, through the Gmail and Google Sheets connectors and the routines API | Reading and recording a real reply has not been tested; it needs the owner to reply to the test confirmation from the personal address. |
| 2026-11-27 | Reply-to-cancel test and promotion drafts (T-025, T-026) | The owner replied "I can't make it" to the test confirmation from the personal test address. Claude ran the routines' reply search: it found only that reply, matched it to the confirmation's thread in the Email log, checked the sender was a test recipient, recorded a Withdrawals row and labelled the reply BCK-processed, after which the search came back empty. With the closing time temporarily moved, Status showed Test Volunteer 02 withdrawn and Test Volunteer 03 moved from waitlisted to active; a promotion for Test Volunteer 03, in the owner's wording, was saved as a Gmail draft to the test addresses, not sent. Owner decisions recorded: one request per week stands; email only; promotions only after operator approval, in test mode too; read only reply threads unless the kitchen's own email becomes available. Waitlist and promotion templates updated; both routines updated. | Claude, through the Gmail and Google Sheets connectors and the routines API; owner sent the reply | The promotion draft has not been sent or reviewed by the owner. Scheduled runs have not fired yet (first: Tue 12/1). |
| 2026-11-28 | Tuesday sign-up email wording and conduct video (T-022, FR-11) | The owner supplied the Tuesday wording and pointed to the conduct video in the team's shared drive. Claude found the file (anyone with the link can view it; it is owned by another team member's account, so it was not changed), put its link in Email setup, and loaded the wording with four changes noted for the owner (general greeting for the BCC email, added safety-video line, "we will email you" instead of "notified right away", added close time). Claude copied the confirmed weekly tasks to Sat 12/5/2026 in the Schedule (all Ready), so the Tuesday 12/1 run can send its test email. | Claude, through the Google Drive and Google Sheets connectors; owner approved the four changes on 2026-11-28 | No email was sent; the Tuesday run first fires 12/1. |

## Owner walkthroughs and feedback

### 2026-11-16: M1 demo walkthrough (T-009)

Run by the project owner at <https://andrewmiaao.github.io/SPUR-AI-Research/kitchen/demo/>. All entries below are as reported by the owner.

- **Time:** about 10 seconds. Run in Google Chrome on a Mac. The owner reported no setup steps.
- **Feedback:** the owner expected M1 to be a more fleshed-out idea with more features, but said the result is good.
- **Blockers:** none reported.
- **Decisions:** none reported.
- **New ideas:** make the demo more of a form, with fields such as name and job preferences. Added under `Later` in BACKLOG.md.

## How to update

After a work session, report the date (or “today”), milestone/task, and time spent.
Entries can be approximate; identify them as estimates. At the end of each week, total
the entries and update the plan based on both hours and outcomes. After 2–3 full weeks,
use the observed pattern to recalibrate the schedule. Keep the 50% effort buffer; actual
capacity changes calendar estimates, not the effort estimates themselves.

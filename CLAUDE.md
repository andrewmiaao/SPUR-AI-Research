# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

The repo is named "SPUR AI Research" (exploring sustainability topics with AI agents), but its active project is the **Brooklyn Community Kitchen AI Assistant**: an operational tool for a small nonprofit's five board members and one part-time helper. It covers weekly volunteer shift sign-ups with caps and waitlists, a volunteer master spreadsheet, scheduled emails, donation tracking, and expense/budget reports. Since 2026-11-18 (spec v0.3.2, draft awaiting owner approval) v1 is built from **Google Forms, Google Sheets and Gmail** on free Google accounts (no paid Google Workspace, no Apps Script), and **the AI agent (Claude) does the automation**. Open-ended collaboration with the board stays a later phase.

There is no application code yet. There is no build, lint or test tooling. The repo has:

- Planning docs at the root: `CONCEPT-IDEA.md` → `SPECIFICATION.md` → `PLAN.md` → `BACKLOG.md`, plus `WORK-LOG.md`.
- `docs/`: a static GitHub Pages site (`index.html` is the SPUR placeholder landing page; `.nojekyll` disables Jekyll). It is served straight from `/docs` with no build step.
- The repository will be shared with the kitchen's board (not yet, as of 2026-11-20): never commit volunteer, donor or financial data, or any key.
- `.vscode/mcp.json`: MCP servers for VS Code/Copilot (GitHub, Context7, Microsoft Learn, Tavily, memory, sequential-thinking, filesystem, Playwright). The Tavily key is a prompt input. Never hard-code it.

## Planning workflow (from `.github/copilot-instructions.md`)

- The four planning docs are the source of truth. Check each doc's **status and reviewer sign-off** before relying on it. Current state: concept `Approved`; spec v0.2.2, plan and backlog approved by the owner on 2026-11-13; spec v0.3.2 and the re-planned M2–M6 backlog and estimates (2026-11-18) are drafts awaiting owner approval. That approval covers the documents only: the spec's open questions, readiness checklist and implementation gates are still open, and blocked or unestimated backlog tasks stay blocked.
- Order is concept → spec → plan → backlog → implementation. Backlog items must trace to spec stories/requirements (US-xx, FR-xx). New ideas go under `Later`.
- **Do not choose** a language, framework, data store, auth approach, email provider or other undecided architecture. Write it up as a proposal with rationale and rejected alternatives for the owner to review (see the pattern in `PLAN.md` §6).
- Many requirements are blocked on open questions (OQ-01…OQ-16 in `SPECIFICATION.md` §12). If a requirement depends on an open OQ, stop and record the blocker. Don't invent the behavior.
- Do not claim work is approved, reviewed, deployed or complete unless the documented criteria are met. Report exactly what was verified.
- For research: cite credible sources, separate evidence from interpretation, state uncertainty, and never invent sources, quotations or data.

## Current milestone scope (M0/M1, demo production release targeted for 2026-11-21)

- **M0:** a minimal Brooklyn Community Kitchen entry shell deployed to a real production URL. The proposal is a `/kitchen/` subpath under `docs/` so the existing SPUR root page stays intact. Nothing is done until the deployed URL (not a local preview) loads on desktop and phone.
- **M1:** a fake-data prototype using plain HTML/CSS plus a little browser JS, with hard-coded fictional data and state kept in the page only. It shows three states: choosing a task, a full task putting the request on the waitlist, and a second task request in the same week being rejected.
- Not allowed in M0/M1: real personal or financial data, persistence, form submission to live systems, Google Sheets/Gmail/payment integrations, operator auth, any Squarespace edits (blocked on OQ-16), new accounts, and any cost. The budget is close to $0, and any spend needs owner approval.

## Domain rules that are easy to get wrong

- **One task per volunteer per week.** A second request is rejected even when the times don't overlap (spec §8, FR-04).
- **The weekly scheduled emails (Wednesday signup, Friday confirmation) go out on the agent's scheduled runs without operator approval** (owner decision 2026-11-18, spec §1.1); the agent holds and flags a batch if the wording, schedule, form or recipient list doesn't match. Waitlist notices need no approval either; promotions and other one-off emails need operator approval until OQ-21 is decided. Volunteer email is sent from the kitchen's Gmail account. Public shift block caps: 7 (7:30 a.m.) and 9 (11:00 a.m.). The agent isn't always running, so rules that must always hold (caps, waitlist order, one request per week) are spreadsheet formulas over the Google Form timestamps, not agent logic.
- **Public form submissions never write to the master profile sheet.** Only authenticated operators edit volunteer profiles (FR-15/FR-16). Sign-up/waitlist records live in a separate sheet, linked by email. The public form never shows stored volunteer information, including emails. Email matching happens only in the backend, for operator review, and there is no prefill.
- The public form shows only two shift blocks, 7:30 a.m. and 11:00 a.m. The detailed task table with caps is the internal operating schedule.
- **Owner decisions 2026-12-02 (not yet built):** sign-ups never close; each new sign-up gets its confirmation or waitlist notice within about an hour (hourly runs, all week); every Saturday at 1:00 p.m. the week rolls over for new sign-ups; the week's sign-ups (with attendance), withdrawals and email-log rows are archived, then cleared, after the shift (moved later on 2026-12-04, Sunday evening suggested); tasks, times and caps are the same every week. Board members use a read-only claude.ai chat page that answers from a workbook snapshot stored in the page (no Google access for the board), from one board Claude account the owner creates with a placeholder email (a free plan worked in the owner's test, 2026-12-04); only the owner's account refreshes the snapshot, and sends and changes go through the owner's Claude account. Board guide pages: `docs/kitchen/board/`.
- All scheduled times are US Eastern and follow DST: signup email Wed ~2:30 p.m.; the Fri 6:00 p.m. close and Fri ~6:30 p.m. confirmations (owner decision 2026-12-01) are superseded by the 2026-12-02 decisions above. The scheduled runs and the operator workbook's tab layout are in RUNBOOK.md.
- **Attendance (owner decision 2026-12-04, built in the test workbook):** operators mark `Attended` / `No-show` / `Withdrew` in 'Saturday Shifts' column I; blank means not marked, never a no-show. The agent never writes it. FR-20, T-057.
- Donation records contain **no operator identity**. They come automatically from the payment system. Recording them is paused since 2026-12-04 (owner decision): the runs no longer read Zeffy email, which went to the owner's school inbox; it resumes on the kitchen's own email account (T-027). The hourly run (T-053) ends by refreshing the board chat's snapshot (owner decision 2026-12-04).
- There is no onboarding/training workflow, and since 2026-12-02 the Wednesday email no longer carries the compliance video link either (owner decision; FR-11). The spec still lists US-05 as a blocked Must, which is a known inconsistency.
- November 21 is a **demo production release**: the M0/M1 demo live at a production URL with fake data. It is not the v1 release.
- Failed saves, sends or report calculations must never look like success or a valid zero.

## Work log

`WORK-LOG.md` records hours **the owner reports**. Never infer time from chat activity, and treat unreported time as unknown, not zero.

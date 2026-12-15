---
name: r2-agent
description: Autonomous job search, founder cold email, and browser automation skill suite using `ardia` CLI.
---

# Job Search & Cold Outreach Skill Suite

This skill orchestrates an end to end job search, startup research, and founder cold outreach workflow using the user's own logged in browser via `ardia` CLI. It is designed to be universal for any candidate and any tech stack.

## 1. Resume & Profile Discovery (Mandatory First Step)

1. Check the root of the current working directory for a resume file (`resume.pdf`, `cv.pdf`, `resume.md`, `resume.txt`, or `CV.pdf`).
2. If no resume file is found in the working directory root, stop and ask the user for the absolute path to their resume file before running any browser commands.
3. Read the resume thoroughly and extract a structured candidate profile in memory:
   1. `name`: Full legal name.
   2. `email`: Primary contact email.
   3. `phone`: Phone number with country code.
   4. `location`: City, country, and current timezone (e.g. `IST UTC+5:30`).
   5. `remote_pref`: Remote, hybrid, onsite, and timezone overlap capability.
   6. `target_roles`: If the user explicitly specified roles (e.g. Full Stack, Frontend, Backend, Founding Engineer, Solutions/Support), use those. Otherwise infer them from the resume summary and recent job titles.
   7. `excluded_roles`: Unless the user explicitly asks for them, exclude senior management and lead titles (`lead`, `head of`, `vp`, `director`, `manager`, `principal`, `staff`).
   8. `stack`: Exact languages, frontend frameworks, backend frameworks, databases, and infra tools listed on the resume.
   9. `proof_points`: 3 concrete, verifiable achievements with real numbers (e.g. users served, products sold, GitHub stars, revenue, or systems built from scratch).
   10. `links`: GitHub, portfolio website, LinkedIn.
4. Never invent experience, metrics, companies, or skills that are not present in the resume.

## 2. Workspace Tracking Files

Create two tracking files in the workspace root before starting outreach:

### `TRACK.md`

```markdown
# Job Applications & Cold Emails Tracker

**Target:** <N> Applications | <M> Cold Emails
**Current Count:** 0 Applications | 0 Cold Emails

## Job Applications

| #   | Company | Role | Source / Link | Status | Date |
| --- | ------- | ---- | ------------- | ------ | ---- |

## Cold Emails

| #   | Company | Founder / Contact | Email | Role / Context | Status | Date |
| --- | ------- | ----------------- | ----- | -------------- | ------ | ---- |
```

### `EMAILS.md`

```markdown
# Extracted Founder & Hiring Emails
```

## 3. Skill Modules

Read and follow each module in this directory:

1. [browser-use.md](browser-use.md): Complete `ardia` CLI reference for driving the browser, handling `policy_refused` / `uBO blank` extension tabs, bypassing `window.confirm`, persisting `state` across timeouts, handling file uploads, and closing temporary tabs.
2. [research-jobs.md](research-jobs.md): Deep research workflow for finding recent, less competitive startup roles across Hacker News _Who is hiring?_, Wellfound, YC Work at a Startup, and direct `/careers` pages.
3. [research-emails.md](research-emails.md): Extracting founder and engineering team emails from startup posts and company pages, deduplicating them, and writing them comma separated into `EMAILS.md`.
4. [how-to-apply.md](how-to-apply.md): Step by step application flows for Wellfound, YC Work at a Startup, Ashby, Greenhouse, Lever, and custom `/careers` forms, plus post submit verification.
5. [how-to-cold-email-the-better-way.md](how-to-cold-email-the-better-way.md): Rules for writing direct, human, zero AI slop cold emails and sending them in safe batches via Gmail in `ardia repl`.

## 4. End to End Execution Loop

1. **Verify Browser State:** Run `ardia windows` or `ardia browse tab` to confirm Ardia is attached to a normal `https://` tab and not stuck on a `chrome-extension://` page.
2. **Research Phase:**
   1. Open Hacker News _Who is hiring?_ (`https://news.ycombinator.com/submitted?id=whoishiring`) in `ardia repl`.
   2. Extract matching startup roles and founder/hiring emails across the latest monthly threads.
   3. Append unique emails to `EMAILS.md` separated by `, `.
   4. Open Wellfound (`https://wellfound.com/jobs`) and `startup.jobs` to build a queue of direct startup applications.
3. **Outreach Phase (Alternate Batches):**
   1. Run a batch of 6 to 8 cold emails in Gmail using `adia repl --timeout 3m`.
   2. Update `TRACK.md` immediately with the exact sent rows and increment `Current Count`.
   3. Run a batch of 15 to 20 job applications on Wellfound or direct career pages using `ardia repl --timeout 5m`.
   4. Update `TRACK.md` immediately with the exact applied rows and increment `Current Count`.
4. **Cross Check & Audit:**
   1. Before logging any row in `TRACK.md`, confirm the action actually succeeded (e.g. `Applied` badge visible, confirmation URL reached, or Gmail Compose closed after clicking Send).
   2. Never log failed, disabled, or skipped forms.
   3. Deduplicate company + role and email addresses against `TRACK.md` before every batch so you never apply or email twice.
5. **Cleanup:**
   1. At the end of the session, run `ardia repl --close 'await closeTabs()'` so no temporary tabs remain open in the user's browser.
   2. Never close or navigate the user's own pre existing tabs.

## 5. Quality & Anti Slop Standards

1. Do not use generic AI filler in emails, cover notes, or status reports.
2. Do not rely on top search results or crowded mainstream job boards when the user asks for deep research on less competitive startups.
3. Always report exact counts from `TRACK.md` and `EMAILS.md` in your final summary.

## 6. Handling Multi Agent & Subagent Workflows

1. When running large outreach targets (e.g. 100 applications + 100 cold emails), split research from execution only if the user allows web search. If the user specifies `adia` only, keep all browsing inside `ardia repl`.
2. Never run two `ardia repl` write loops against the same browser tab simultaneously. Use separate tabs (`openTab`) for research (HN, Wellfound) and sending (Gmail).
3. If a background `ardia repl` task exceeds 90s, re run with `--timeout 3m` or `--timeout 5m` and reduce batch size to 6 to 8 emails or 15 applications.

## 7. Profile Syncing Workflow (When Requested)

1. If the user asks to sync their job board profiles from their resume before applying:
   1. Open each requested platform (`Indeed`, `Naukri`, `Foundit`, `Cutshort`, `Instahyre`, `Wellfound`) in `ardia repl`.
   2. Upload the latest PDF resume using `input[type="file"]` (`setInputFiles` or `upload`).
   3. Update headline, bio/summary, current role, experience entries, skills, and projects to match the resume verbatim.
   4. Remove duplicate experience entries (override `window.confirm = () => true` before clicking Delete on Wellfound).
   5. Re read the saved profile page to confirm `Profile last updated` or field values actually persisted.

## 8. Pre Flight Checklist

1. Resume located in workspace root (or path provided by user).
2. Candidate profile extracted (`name`, `email`, `phone`, `location`, `stack`, `proof_points`, `links`).
3. `TRACK.md` and `EMAILS.md` created in workspace root.
4. `ardia browse tab` confirms a normal `https://` tab is active (not `chrome-extension://`).
5. Target roles and excluded roles confirmed.
6. First batch of HN _Who is hiring?_ leads extracted and saved to `EMAILS.md`.
7. First batch of 6 to 8 cold emails sent and logged in `TRACK.md`.
8. First batch of 15 to 20 job applications submitted and logged in `TRACK.md`.

## 9. Final Verification Before Stopping

1. Count rows in `TRACK.md` under `Job Applications` and `Cold Emails` and verify they match `Current Count`.
2. Verify `EMAILS.md` contains no duplicate emails and is formatted as a clean comma separated list.
3. Run `ardia repl --close 'await closeTabs()'` to close all temporary tabs opened by the agent.
4. Report exact verified counts, file paths, and any platforms that hit rate limits or required manual input.

## 10. Example End to End Run Sequence

1. **Turn 1 (Setup):** Locate `resume.pdf`, extract candidate profile, create `TRACK.md` and `EMAILS.md`.
2. **Turn 2 (Research):** Open HN _Who is hiring?_ (`50716606`), extract 25 startup roles + emails, write clean comma separated emails to `EMAILS.md`.
3. **Turn 3 (Cold Emails Batch 1):** Open Gmail in `ardia repl --timeout 3m`, send 8 cold emails, log rows 1 to 8 in `TRACK.md`.
4. **Turn 4 (Applications Batch 1):** Open Wellfound (`https://wellfound.com/jobs`), scroll, collect 25 `/jobs/\d+` links, apply in `ardia repl --timeout 5m`, log confirmed applications in `TRACK.md`.
5. **Turn 5+ (Repeat):** Alternate between older HN _Who is hiring?_ months (for fresh, uncrowded founder emails) and deeper Wellfound / `startup.jobs` / `/careers` pages until the user's target count is reached.
6. **Final Turn:** Audit `TRACK.md` and `EMAILS.md`, run `ardia repl --close 'await closeTabs()'`, and present the verified summary.

## 11. Universal Adaptation Rules

1. Never hardcode a candidate's name, email, phone, or GitHub URL in any script. Always bind them from the parsed resume object at the start of the session.
2. Always respect the user's explicit exclusions (e.g. no lead roles, no enterprise consulting, remote only, or specific countries).
3. If the user asks to stop, pause, or switch platforms mid run, immediately save `TRACK.md` and `EMAILS.md`, close temporary tabs with `closeTabs()`, and report the exact counts.
4. Keep all browser interactions inside `ardia` CLI unless the user explicitly asks for web search.
5. Never use generic AI filler in any message sent on the user's behalf.

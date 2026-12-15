# r2-agent

An autonomous job search, startup research, and founder cold outreach skill suite powered by `ardia` CLI. Drop this folder into any AI coding agent, point it at your resume, and it will drive your own logged in browser to find less competitive startup roles, apply directly, cold email founders via Gmail, and log every action in `TRACK.md` and `EMAILS.md`.

## What This Is

`r2-agent` is a modular 6 file skill system designed for engineers and builders who want high volume, high signal outreach without manual tab clicking or generic AI spam:

1. [SKILL.md](SKILL.md): The root orchestrator that discovers your resume (or asks for its path), extracts your profile, initializes `TRACK.md` and `EMAILS.md`, and coordinates the full loop.
2. [browser-use.md](browser-use.md): Complete `ardia repl` operational guide (batching, `--timeout 3m`/`5m`, `policy_refused` recovery, `state` persistence, `window.confirm` bypass, `setInputFiles`).
3. [research-jobs.md](research-jobs.md): Deep startup job discovery across Hacker News *Who is hiring?*, Wellfound, `startup.jobs`, and YC Work at a Startup, filtering out lead/management roles and big tech spam.
4. [research-emails.md](research-emails.md): Founder and engineering email extraction, obfuscation normalization, deduplication, and comma separated storage in `EMAILS.md`.
5. [how-to-apply.md](how-to-apply.md): Concrete Playwright/Ardia application loops for Wellfound, YC Work at a Startup, Ashby, Greenhouse, Lever, and direct `/careers` pages.
6. [how-to-cold-email-the-better-way.md](how-to-cold-email-the-better-way.md): Zero AI slop cold email framework (under 90 words, concrete proof points) and batched Gmail sending.

## Why This Is Better (And the Only Efficient Way)

1. **Uses your real logged in browser (`ardia` CLI):** No brittle headless logins, no 2FA blocks, no cookie exporting. The agent operates inside your authenticated Gmail, Wellfound, YC, Naukri, Indeed, and Foundit sessions.
2. **Batched REPL execution instead of 1 shell call per click:** Packing 15 to 20 applications or 6 to 8 Gmail sends into a single `ardia repl --timeout 3m` loop cuts execution time by 10x and avoids context bloat.
3. **Targets less competitive, high signal startups:** Instead of competing with 1,000+ applicants on LinkedIn Easy Apply, it mines 6 to 10 months of Hacker News *Who is hiring?* threads, deep Wellfound pages, and direct `/careers` pages where founders actually read every message.
4. **Zero AI slop:** Strict banned phrase list, no em dashes, no fake flattery, and under 90 words per email so founders actually read and reply.
5. **100% universal:** Never hardcodes any candidate's details. It reads whatever resume is in the workspace root (or asks for the path) and adapts every email, cover note, and role filter to that candidate.

## Capabilities

1. **Autonomous Resume & Profile Discovery:** Automatically locates `resume.pdf` / `cv.pdf` / `resume.md` in the working directory or prompts the user for the path.
2. **Deep Startup & Email Mining:** Scrapes HN *Who is hiring?* threads, company `/careers` and `/about` pages, and GitHub repos to extract verified founder/hiring emails into `EMAILS.md`.
3. **High Volume Direct Applying:** Submits tailored applications on Wellfound, YC Work at a Startup (respecting the 5/week cap), `startup.jobs`, Ashby, Greenhouse, and Lever.
4. **Batched Founder Cold Emailing:** Composes and sends personalized, fact based cold emails directly from your Gmail in safe batches of 6 to 8.
5. **Job Board Profile Syncing:** Uploads your latest PDF resume and updates bio, headline, experience, and removes duplicate entries across Indeed, Naukri, Foundit, Cutshort, Instahyre, and Wellfound.
6. **Verified Tracking:** Logs every confirmed application and sent email in `TRACK.md` with live counts, and never marks a failed or disabled form as complete.

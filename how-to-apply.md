# How to Apply for Jobs

Use the exact details from the user's resume (`name`, `email`, `phone`, `location`, `stack`, `proof_points`, `links`). Never fabricate job titles, years of experience, or metrics.

## 1. Standard Application Details

Prepare these values from the resume before opening any application form:
1. **Full Name, Email, Phone, Location:** Exact match from the resume header.
2. **Links:** GitHub, Portfolio, LinkedIn.
3. **Resume File:** Absolute path to the user's PDF resume (e.g. `/abs/path/to/resume.pdf`).
4. **Short Application Note (2 to 3 sentences, max 350 characters):**
   ```text
   Hi! I'm <Name>, a <Primary Role> (<Top 4 Stack Items>). <Proof Point 1>, <Proof Point 2>, and <Proof Point 3>. GitHub: <GitHub URL> | Portfolio: <Portfolio URL>. Would love to chat!
   ```
5. **Salary / Notice Period / Work Authorization:** Use the user's stated preferences or `Open / Negotiable` and `Immediate` (or exact notice period). Never guess visa status; if a role requires citizenship/work authorization the user does not have, skip it.

## 2. Wellfound (`/jobs/<id>`) Application Flow

1. Collect `/jobs/\d+` URLs from `https://wellfound.com/jobs` (sorted by Most recent).
2. Run in batches of 15 to 20 with `ardia repl --timeout 5m`:

```js
const applied = [];
for (const u of links) {
  try {
    await wf.goto(u);
    await wf.wait(1200);
    const title = await wf.title();
    if (/\b(lead|head of|vp|director|manager|principal|staff)\b/i.test(title)) continue;

    const applyBtn = wf.getByRole('button', { name: /Apply/i }).first();
    if (await applyBtn.count() > 0 && await applyBtn.isEnabled()) {
      await applyBtn.click();
      await wf.wait(1000);

      const ta = wf.locator('textarea');
      if (await ta.count() > 0) {
        await ta.first().fill(applicationNote);
      }

      const sendBtn = wf.getByRole('button', { name: /Send application|Submit|Apply/i }).last();
      if (await sendBtn.count() > 0 && await sendBtn.isEnabled()) {
        await sendBtn.click();
        await wf.wait(1200);
        applied.push({ url: u, title });
      }
    }
  } catch (e) {}
}
```

## 3. YC Work at a Startup (`workatastartup.com/jobs/<id>`)

1. Remember the **5 applications/week** cap on many accounts.
2. On `workatastartup.com/jobs/<id>`, `Apply` is an `<a>` link (`getByText('Apply', { exact: true }).first()`), not a `<button>`:

```js
for (const u of jobUrls) {
  try {
    await app.goto(u);
    await app.wait(1500);
    const title = await app.title();
    if (/\b(lead|head of|vp|director|manager|principal|staff)\b/i.test(title)) continue;

    const applyEl = app.getByText('Apply', { exact: true }).first();
    if (await applyEl.count() > 0) {
      await applyEl.click();
      await app.wait(1200);
      const ta = app.locator('textarea');
      if (await ta.count() > 0) {
        await ta.first().fill(applicationNote);
        const sendBtn = app.getByRole('button', { name: /Send/i }).first();
        if (await sendBtn.isEnabled()) {
          await sendBtn.click();
          await app.wait(1200);
          applied.push({ url: u, title });
        }
      }
    }
  } catch (e) {}
}
```

## 4. Direct `/careers` Pages (Ashby, Greenhouse, Lever)

1. Open the job URL and click the `Apply` button/tab if the form is not immediately visible.
2. Call `await page.form()` to inspect every field's `ref`, `label`, `type`, `required`, and `<select>` options.
3. Upload the resume PDF using `setInputFiles`:
   ```js
   const fileInput = page.locator('input[type="file"]').first();
   if (await fileInput.count() > 0) {
     await fileInput.setInputFiles(resumePath);
   }
   ```
4. Fill all required text inputs, selects, and radio buttons using the extracted resume data.
5. Click Submit only when `isEnabled()` is true, wait 2 seconds, and verify confirmation text (`Application submitted`, `Thank you`, or `Applied`) before logging in `TRACK.md`.

## 5. Logging Rules

1. Log every confirmed application in `TRACK.md` immediately after each batch.
2. Include `#`, `Company`, `Role`, `Source / Link`, `Status` (`Applied`), and `Date` (`YYYY-MM-DD`).
3. Update `**Current Count:** X Applications | Y Cold Emails` at the top of `TRACK.md`.

## 6. Handling Common Application Edge Cases

1. **Extra required questions:** If `Send` / `Submit` remains disabled (`isEnabled() === false`), inspect the form with `await page.form()` to see which required field is empty (e.g. years of experience, location, work authorization, or a custom question).
2. **External redirect links:** On Wellfound or `startup.jobs`, some `Apply` buttons open an external ATS (Ashby, Greenhouse, Lever, Typeform, Tally, Google Forms). Check `page.url()` after clicking `Apply` to see if it redirected.
3. **Typeform / Tally / Google Forms:** If a form uses Typeform, call `snapshot(page, { interactive: true })` to step through questions one screen at a time, or skip if it requires a 20 minute video/essay when high volume is the goal.
4. **Rate limits:**
   1. YC Work at a Startup caps applications at **5 per week** on many accounts.
   2. Wellfound allows high volume, but if you hit a rate limit or CAPTCHA, stop immediately and report the block to the user.

## 7. Profile & Resume Syncing Before Applying

1. Before mass applying on platforms like Wellfound, Cutshort, Instahyre, Naukri, or Foundit, ensure the profile matches the latest resume:
   1. Upload the latest PDF resume.
   2. Update the bio/summary and headline.
   3. Remove duplicate experience entries.
   4. Add the current role and recent projects.
2. Always verify the saved state by re reading the page text or input value after clicking Save.

## 8. Cross Checking `TRACK.md`

1. Never log an application in `TRACK.md` unless:
   1. The Submit/Send button was clicked while enabled, AND
   2. Either the confirmation state (`Applied`, `Thank you`, `Application submitted`) appeared or the modal closed cleanly without an error banner.
2. Keep `#` sequential (`1, 2, 3, ...`) and update `**Current Count:** X Applications | Y Cold Emails` after every single batch.

## 9. Example `TRACK.md` Entries

```markdown
# Job Applications & Cold Emails Tracker
**Target:** 100 Applications | 100 Cold Emails
**Current Count:** 2 Applications | 2 Cold Emails

## Job Applications
| # | Company | Role | Source / Link | Status | Date |
|---|---------|------|---------------|--------|------|
| 1 | Revion (W26) | Founding Engineer | https://www.workatastartup.com/jobs/123479 | Applied | 2026-12-14 |
| 2 | Azodha | Backend + DevOps Engineer | https://wellfound.com/jobs/5314762-backend-devops-engineer-ai-native-care-orchestration-platform | Applied | 2026-12-14 |

## Cold Emails
| # | Company | Founder / Contact | Email | Role / Context | Status | Date |
|---|---------|-------------------|-------|----------------|--------|------|
| 1 | Taskdesk | Hiring Team | hiring@taskdesk.dev | Software Engineer (HN Dec 2026) | Sent | 2026-12-14 |
| 2 | Kaida | Max | max@kaida.dev | Full-Stack Engineer (HN Dec 2026) | Sent | 2026-12-14 |
```

## 10. When to Stop or Pause

1. If a platform presents a CAPTCHA or "verify you are human" challenge, stop immediately and ask the user to complete it in their visible browser.
2. If you hit a weekly or daily application cap (e.g. YC's 5/week limit), switch to another source immediately rather than retrying.

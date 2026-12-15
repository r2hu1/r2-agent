# How to Cold Email Founders (No AI Slop)

Founders read dozens of generic AI generated emails every day and delete them in 2 seconds. Write like a real engineer messaging another builder: short, specific, factual, and zero fluff.

## 1. Strict Anti Slop Rules

1. **Banned phrases (never use):**
   1. "I hope this email finds you well"
   2. "I am writing to express my interest"
   3. "I am thrilled / excited / passionate about"
   4. "Proven track record", "fast paced environment", "hit the ground running"
   5. "Leverage", "synergy", "dynamic", "cutting edge", "innovative solutions"
2. **No em dashes or robotic transitions:** Write plain, direct sentences.
3. **Under 90 words total:** If the email takes more than 15 seconds to read on a phone, it is too long.
4. **No fake flattery:** Do not praise their "inspiring mission" unless you cite a specific technical detail from their product or post.

## 2. Winning Email Structure

1. **Subject Line:**
   `<Role> (<1 concrete proof point>) | <Company>`
   Example: `Full-Stack Engineer (Built & sold RosterPro, 600+ GH stars) | Taskdesk`
2. **Opening (1 line):**
   `Hi <Company> team,` (or `Hi <Founder First Name>,` if known)
   `Saw your <Role> opening on <Source> and wanted to reach out directly.`
3. **Proof Points (3 short bullets, 1 line each):**
   1. Core stack + years/focus (`I'm <Name>, a <Role> (<Top 4-5 Technologies>):`)
   2. Bullet 1: Biggest shipped product or exit with real numbers.
   3. Bullet 2: Relevant startup / founding engineer / production backend+frontend work.
   4. Bullet 3: Current work or open source highlight (GitHub stars, tools built).
4. **Links & Close (2 lines):**
   `GitHub: <URL> | Portfolio: <URL>`
   `Would love to chat if you're still looking.`
   `Best,`
   `<Name>`
   `<Phone>`

## 3. Sending via Gmail in `ardia repl`

Send in **batches of 6 to 8 emails** with `--timeout 3m` (each email takes roughly 8 to 10 seconds):

```js
const gm = await openTab('https://mail.google.com/mail/u/0/#inbox');
await gm.wait(3000);

const sent = [];
for (const l of leads) {
  try {
    await gm.getByRole('button', { name: 'Compose' }).click();
    await gm.wait(1000);

    await gm.locator('input[aria-label="To recipients"], input[peoplekit-id]').first().fill(l.to);
    await gm.keyboard.press('Enter');

    await gm.locator('input[name="subjectbox"]').first().fill(
      `${l.role} (${topProofPoint}) | ${l.company}`
    );

    const body = [
      `Hi ${l.contact || l.company + ' team'},`,
      ``,
      `Saw your ${l.role} opening on ${l.source || 'HN'} and wanted to reach out directly.`,
      ``,
      `I'm ${user.name}, a ${user.primaryRole} (${user.topStack}):`,
      `* ${user.proof1}`,
      `* ${user.proof2}`,
      `* ${user.proof3}`,
      ``,
      `GitHub: ${user.github} | Portfolio: ${user.portfolio}`,
      ``,
      `Would love to chat if you're still looking.`,
      ``,
      `Best,`,
      `${user.name}`,
      `${user.phone}`
    ].join('\n');

    await gm.locator('div[aria-label="Message Body"]').first().fill(body);
    await gm.getByRole('button', { name: /Send/i }).first().click();
    await gm.wait(1500);
    sent.push(l);
  } catch (e) {}
}
return { sentCount: sent.length, sent };
```

## 4. Verification & Logging

1. Check `sentCount` returned by `ardia repl`.
2. Log only confirmed sent emails in `TRACK.md` under `Cold Emails` with `#`, `Company`, `Founder / Contact`, `Email`, `Role / Context`, `Status` (`Sent`), and `Date`.
3. Update `**Current Count:** X Applications | Y Cold Emails` at the top of `TRACK.md`.

## 5. Personalizing Without Wasting Time

1. **Use the exact role name** from the post (`Founding Full Stack Engineer`, `Backend Engineer`, `Product Engineer`) instead of a generic `"Software Engineer"` whenever possible.
2. **Use the founder's first name** if it appears in the email (`dave@evanlee.co.uk` -> `Hi Dave,`, `leon@literal-labs.ai` -> `Hi Leon,`). Otherwise use `Hi <Company> team,`.
3. **Reference the source** (`Saw your <Role> post on HN` or `Saw your <Role> opening on your careers page`).
4. **Match proof points to the role:**
   1. For **Founding / Full Stack** roles: lead with shipped products, end to end ownership, and user/revenue numbers.
   2. For **Backend / Infra / AI** roles: lead with database/API architecture, offline first sync, or AI agent/LLM tooling.
   3. For **Frontend / Product** roles: lead with React/Next.js/TypeScript UI architecture and product polish.

## 6. Gmail DOM & Timing Gotchas

1. **Recipient chip confirmation:** After filling `input[aria-label="To recipients"], input[peoplekit-id]`, always press `Enter` (`await gm.keyboard.press('Enter')`) so Gmail converts the text into a valid recipient chip before clicking Send.
2. **Wait between sends:** Wait `1500ms` after clicking Send so Gmail dispatches the XHR and closes the Compose window cleanly before opening the next Compose modal.
3. **Multiple Compose windows:** If a previous Compose window failed to send, press `Escape` or close drafts before starting the next email so `.first()` does not target a stale draft.
4. **Timeout safety:** Keep batches to **6 to 8 emails** with `--timeout 3m`. A batch of 10+ emails can exceed 90s and leave the last email in an unknown state.

## 7. Example Cold Email (Under 85 Words)

```text
Subject: Founding Full-Stack Engineer (Built & sold RosterPro, 600+ GH stars) | Taskdesk

Hi Taskdesk team,

Saw your Software Engineer post on HN and wanted to reach out directly.

I'm Rahul, a full-stack engineer (TypeScript, React/Next.js, Node.js, PostgreSQL):
* Built & sold RosterPro, a restaurant platform used by 2,500+ restaurants
* Founding Engineer at Tayst AI (US startup), built backend, microservices, and auth from scratch
* Currently building offline-first sync (Tauri/SQLite/Postgres) at SonarBook and open-source AI agent tooling (600+ GitHub stars)

GitHub: https://github.com/r2hu1 | Portfolio: https://r2hu1.is-a.dev

Would love to chat if you're still looking.

Best,
Rahul Rajput
+91 81080 68981
```

## 8. Adapting the Template for Any Candidate

Replace the placeholders dynamically from the user's resume:

1. **Junior / New Grad Candidate:**
   1. Lead with 2 shipped projects (live URLs + GitHub repos + tech stack).
   2. Mention any hackathon wins, internships, or open source PRs.
2. **Senior / Founding Engineer Candidate:**
   1. Lead with systems owned end to end, scale/revenue/user metrics, and architecture decisions.
   2. Keep the tone peer to peer, never deferential.
3. **Support / Solutions / Forward Deployed Candidate:**
   1. Lead with customer facing debugging, API integrations, and fast turnaround on production issues.

## 9. Post Send Audit

1. Never log an email in `TRACK.md` if `gm.getByRole('button', { name: /Send/i })` threw an error or timed out.
2. If a batch of 8 emails times out at email 7, check Gmail's `Sent` folder (`https://mail.google.com/mail/u/0/#sent`) in `ardia repl` to verify exactly which emails were dispatched before updating `TRACK.md`.

## 10. Follow Up Rules

1. Do not send automated follow ups in the same session. Wait at least 5 to 7 business days before following up on unanswered cold emails.
2. Keep follow ups to 2 lines: `Bumping this in case it got buried. Still happy to chat if you're hiring for <Role>.`
3. Track any replies or interviews in `TRACK.md` by updating `Status` from `Sent` to `Replied` or `Interview`.

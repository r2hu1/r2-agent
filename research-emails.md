# Researching Founder & Hiring Emails

Extracting direct founder and engineering team emails lets you bypass ATS queues and land directly in the decision maker's inbox. Store all extracted emails in `EMAILS.md` separated by `, `.

## 1. Email Discovery Sources (Ordered by Signal)

1. **Hacker News *Who is hiring?* monthly threads (`https://news.ycombinator.com/submitted?id=whoishiring`):**
   1. Highest signal source: founders and CTOs post their personal or direct team emails (`founder@company.com`, `cto@company.com`, `hiring@company.dev`).
   2. Work backwards from the most recent month (e.g. December -> November -> October -> September -> August -> July -> June -> May -> April -> March).
2. **Startup `/careers`, `/about`, and `/team` pages:**
   1. When a job post links to a company website without an email, open the company root domain and check `/careers`, `/about`, `/contact`, or the footer for `mailto:` links.
3. **GitHub Organization / Repo READMEs:**
   1. Open source startups (especially from HN) often list maintainer emails in their GitHub org profile or `README.md` / `SECURITY.md`.

## 2. Extraction Script for HN *Who is hiring?*

Run this inside `ardia repl` on each monthly thread:

```js
const leads = await hn.evaluate(() => {
  const comments = Array.from(document.querySelectorAll('tr.athing.comtr'));
  const results = [];
  for (const c of comments) {
    if (c.querySelector('td.ind img')?.getAttribute('width') !== '0') continue;
    const text = c.querySelector('.commtext')?.innerText || '';
    const firstLine = text.split('\n')[0].slice(0, 120);

    // Filter for remote/location and target stack
    if (!/(remote|anywhere|global|india)/i.test(text)) continue;
    if (!/(typescript|react|next\.js|nextjs|node|full.?stack|frontend|backend|founding|software engineer|support)/i.test(text)) continue;

    // Exclude lead/management roles and job-seeker comments
    if (/\b(lead|head of|vp|director|manager|principal|staff)\b/i.test(firstLine)) continue;
    if (/^(Location:|SEEKING|Hi!|Subject:)/i.test(firstLine)) continue;

    const emails = [...new Set(
      (text.match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g) || [])
        .map(e => e.trim())
        .filter(e => !/example\.com|sentry\.io|noreply/i.test(e))
    )];
    if (emails.length === 0) continue;

    results.push({ firstLine, emails });
  }
  return results;
});
```

## 3. Extracting Emails from Company Websites

When a startup only provides a URL (no email in the post), visit the site in `ardia repl` and extract `mailto:` links and visible email strings:

```js
const siteEmails = await p.evaluate(() => {
  const mailtos = Array.from(document.querySelectorAll('a[href^="mailto:"]'))
    .map(a => a.href.replace(/^mailto:/i, '').split('?')[0].trim());
  const textMatches = (document.body.innerText.match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g) || []);
  return [...new Set([...mailtos, ...textMatches])];
});
```

## 4. Filtering & Deduplication Rules

1. **Skip personal job seeker emails:** Never include emails from comments starting with `Location:`, `SEEKING`, or `Subject:`.
2. **Skip generic no reply / automated addresses:** Filter out `noreply@`, `no-reply@`, `donotreply@`, `support@` (unless it's a tiny 2 person startup), and `example.com`.
3. **Skip already contacted emails:** Before adding any email to `EMAILS.md`, check `TRACK.md` and existing `EMAILS.md` content so no founder is emailed twice.
4. **Skip big tech / high competition enterprises:** Focus on seed, Series A, and indie startups.

## 5. Formatting `EMAILS.md`

1. Always keep `EMAILS.md` in the workspace root.
2. Store all extracted emails separated by `, ` (comma + space) so the list can be copied or parsed cleanly by any script:

```markdown
# Extracted Founder & Hiring Emails

hiring@taskdesk.dev, contact@talentgroglobal.com, info@serendy.ai, max@kaida.dev, jamesdohn@protonmail.com, leon@literal-labs.ai, careers@docs-docs.com, jobs@evenstamp.com, terawhale@thinkwell-ai.online, careers@proofline.sh
```

3. When adding a new batch of researched emails, append them to the comma separated list in `EMAILS.md` without trailing commas or duplicate entries.
4. Keep a separate mapping in memory (or in `TRACK.md` once sent) of `{ email, company, role, source }` so every cold email is personalized to the exact role and company.

## 6. Finding Founder Emails When Only a Name or Domain Is Known

1. **Check the company's `/team` or `/about` page:** Founders often link their personal blog, X/Twitter, or email directly.
2. **Check GitHub commits:** If the startup has an open source repo linked in their job post, check recent commits or `package.json` `author` field for the founder's email.
3. **Check HN user profile:** Click the HN username of the person who posted the *Who is hiring?* comment (`https://news.ycombinator.com/user?id=<username>`). Many founders list their email or personal site in their HN `about` section.

## 7.Validating Extracted Emails

1. Strip trailing punctuation (`.`, `,`, `)`, `>`) that regexes sometimes capture from prose.
2. Reject image/asset filenames that look like emails (e.g. `logo@2x.png`, `icon@3x.jpg`).
3. Reject placeholder/test domains (`example.com`, `test.com`, `sentry.io`, `wixpress.com`).
4. Lowercase and deduplicate before writing to `EMAILS.md`:
   ```js
   const clean = [...new Set(
     rawEmails
       .map(e => e.replace(/[.,)>]+$/, '').toLowerCase())
       .filter(e => !/\.(png|jpg|jpeg|svg|webp)$/i.test(e))
       .filter(e => !/example\.com|sentry\.io|wixpress\.com|noreply/i.test(e))
   )];
   ```

## 8. Updating `EMAILS.md` Safely

1. Read existing `EMAILS.md` content first.
2. Split existing emails by `,`, trim whitespace, and build a `Set`.
3. Add only new emails from the current research batch.
4. Write the updated comma separated list back to `EMAILS.md` so the file always stays clean, flat, and deduplicated.

## 9. Batching Research + Outreach

1. Extract 20 to 30 emails per HN thread in one `ardia repl` call.
2. Update `EMAILS.md` immediately.
3. Pass batches of 6 to 8 `{ to, company, role, contact }` objects to the Gmail sender in `how-to-cold-email-the-better-way.md`.
4. Never let `EMAILS.md` fall out of sync with `TRACK.md`.

## 10. Example `EMAILS.md` Output

```markdown
# Extracted Founder & Hiring Emails

hiring@taskdesk.dev, contact@talentgroglobal.com, info@serendy.ai, max@kaida.dev, jamesdohn@protonmail.com, leon@literal-labs.ai, careers@docs-docs.com, jobs@evenstamp.com, terawhale@thinkwell-ai.online, careers@proofline.sh, careers@microcom.ca, jobs@springshare.com, josh.holloway@huq.io, leo.green@wirescreen.ai, jobs@voluntas.io, jobs@sadservers.com, careers@scento.com, careers@buildq.ai, careers@helmsted.ai, tim@radar.com, hiring@ledgebrook.com
```

## 11. Common Pitfalls to Avoid

1. **Do not email `noreply@` or ATS bounce addresses** (such as `notifications@greenhouse.io` or `no-reply@ashbyhq.com`).
2. **Do not include markdown formatting inside `EMAILS.md` email strings** (no `<mailto:...>`, no brackets, no quotes).
3. **Do not scrape emails from job seeker "Who wants to be hired?" threads** (`Ask HN: Who wants to be hired?`). Always verify the thread title is `Ask HN: Who is hiring?`.
4. **Always cross check `EMAILS.md` against `TRACK.md`** before starting a new Gmail batch so no founder receives duplicate outreach.

## 12. Handling Obfuscated Emails

1. Some founders obfuscate their email in HN posts (e.g. `founder [at] company [dot] com` or `founder(at)company.com`).
2. Normalize obfuscated patterns before running the email regex:
   ```js
   const normalized = text
     .replace(/\s*\[at\]\s*|\s*\(at\)\s*/gi, '@')
     .replace(/\s*\[dot\]\s*|\s*\(dot\)\s*/gi, '.');
   ```
3. Always verify the normalized email looks valid (`local@domain.tld`) before adding it to `EMAILS.md`.

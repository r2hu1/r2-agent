# Researching Less Competitive Startup Jobs

Mainstream job boards (LinkedIn Easy Apply, Indeed, Naukri) have hundreds of applicants per role within minutes. Focus on direct startup channels where engineers and founders post openings directly.

## 1. Role Filtering Rules

1. **Target roles:** Use the roles specified by the user. If none were specified, infer them from the resume (for example: Full Stack Engineer, Frontend Engineer, Backend Engineer, Founding Engineer, Product Engineer, AI Engineer, Forward Deployed Engineer, Solutions/Support Engineer).
2. **Exclude lead/management roles:** Unless the user explicitly asks for leadership roles, skip any posting whose title matches:
   `/\b(lead|head of|vp|director|manager|principal|staff)\b/i`
3. **Location & Remote matching:** Filter for `remote`, `anywhere`, `global`, or the user's country/city and timezone overlap.
4. **Skip big tech / high competition companies:** Skip large enterprises (e.g. Walmart, Tech Mahindra, large consulting firms) when targeting startups with high shortlisting odds.

## 2. Source 1: Hacker News *Who is hiring?*

HN *Who is hiring?* threads contain hundreds of seed and Series A startups posting direct founder emails and direct `/careers` links.

### Step 1: Fetch Monthly Thread URLs
```js
const hn = await openTab('https://news.ycombinator.com/submitted?id=whoishiring');
await hn.wait(2000);
const threads = await hn.evaluate(() => {
  return Array.from(document.querySelectorAll('.titleline a'))
    .filter(a => a.innerText.includes('Who is hiring?'))
    .slice(0, 10)
    .map(a => ({ title: a.innerText, href: a.href }));
});
```

### Step 2: Extract Matching Startup Roles
Run this inside each monthly thread (`hn.goto(threadUrl)`), paginating with `matched` offsets so you can process 25 at a time:
```js
const jobs = await hn.evaluate((offset) => {
  const comments = Array.from(document.querySelectorAll('tr.athing.comtr'));
  const results = [];
  let matched = 0;
  for (const c of comments) {
    if (c.querySelector('td.ind img')?.getAttribute('width') !== '0') continue;
    const text = c.querySelector('.commtext')?.innerText || '';
    const firstLine = text.split('\n')[0].slice(0, 120);
    if (!/(remote|anywhere|global|india)/i.test(text)) continue;
    if (!/(typescript|react|next\.js|nextjs|node|full.?stack|frontend|backend|founding|software engineer|support)/i.test(text)) continue;
    if (/\b(lead|head of|vp|director|manager|principal|staff)\b/i.test(firstLine)) continue;
    if (/^(Location:|SEEKING|Hi!|Subject:)/i.test(firstLine)) continue;
    matched++;
    if (matched <= offset) continue;
    const emails = [...new Set(text.match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g) || [])];
    const urls = Array.from(c.querySelectorAll('.commtext a')).map(a => a.href);
    results.push({ firstLine, emails, urls: urls.slice(0, 3) });
    if (results.length >= 25) break;
  }
  return results;
}, 0);
```

## 3. Source 2: Wellfound (`https://wellfound.com/jobs`)

Wellfound hosts early stage startups with direct founder/recruiter visibility.

1. Open `https://wellfound.com/jobs` in `ardia repl`.
2. Ensure search filters match the user's target roles and location, and sort by **Most recent**.
3. Scroll down 6 to 10 times to load fresh job cards:
   ```js
   for (let i = 0; i < 8; i++) {
     await wf.evaluate(() => window.scrollTo(0, document.body.scrollHeight));
     await wf.wait(1200);
   }
   ```
4. Extract unique `/jobs/\d+` URLs:
   ```js
   const links = await wf.evaluate(() =>
     [...new Set(
       Array.from(document.querySelectorAll('a'))
         .filter(a => a.innerText.trim() === 'Learn more' || /\/jobs\/\d+/.test(a.href))
         .map(a => a.href)
     )]
   );
   ```

## 4. Source 3: YC Work at a Startup (`https://www.workatastartup.com/jobs`)

1. Use the filtered URL for remote engineering roles sorted by newest:
   `https://www.workatastartup.com/companies?demographic=any&hasEquity=any&hasSalary=any&industry=any&interviewProcess=any&jobType=fulltime&layout=list-compact&remote=yes&role=eng&sortBy=created_desc&tab=any&usVisaNotRequired=any`
2. **Important Cap:** YC Work at a Startup enforces a **5 applications per week** limit on many accounts. Use it only for top priority startups, then switch to Wellfound, `startup.jobs`, or direct `/careers` pages.

## 5. Source 4: `startup.jobs` & Direct `/careers` Pages

1. Open `https://startup.jobs/remote-jobs` and extract role links:
   ```js
   const links = await sj.evaluate(() =>
     Array.from(document.querySelectorAll('a[href*="/"]'))
       .filter(a => /engineer|developer/i.test(a.innerText) && !/lead|head|director|manager|principal|staff/i.test(a.innerText))
       .map(a => ({ text: a.innerText.trim().slice(0, 60), href: a.href }))
   );
   ```
2. Follow links to Ashby (`jobs.ashbyhq.com`), Greenhouse (`job-boards.greenhouse.io`), Lever (`jobs.lever.co`), or company `/careers` pages.

## 6. Deep Research Techniques (Going Beyond Page 1)

1. **Paginate older HN *Who is hiring?* months:** Many small startups still hire from threads 1 to 6 months old, and almost nobody emails them after week 1. Always check the last 6 to 10 monthly threads.
2. **Search within HN threads by stack:** Instead of reading only the top 20 comments, loop through all top level comments (`td.ind img[width="0"]`) and match against the user's exact stack keywords.
3. **Follow GitHub & Indie links:** When an HN comment links to a GitHub repo or personal site, open it to find the founder's email in `README.md`, `package.json`, or commit history if no email was in the HN comment.
4. **Wellfound deep pagination:** Scroll past the first 25 promoted/popular cards on Wellfound. Cards 30 through 120 have far fewer applicants.

## 7. Filtering Out Low Signal & High Competition Roles

1. **Skip promoted enterprise listings** on job boards (large consulting firms, banks, multinational IT services).
2. **Skip roles requiring local citizenship or security clearance** if the user is applying remotely from another country.
3. **Skip unpaid / equity only roles** unless the user explicitly asks for co founder / equity only opportunities.
4. **Check posting date:** Prioritize roles posted within the last 30 days on Wellfound and `startup.jobs`, and the latest 6 to 10 monthly HN threads.

## 8. Structuring Extracted Job Leads

Keep each extracted job lead in a consistent object format before applying or emailing:

```json
{
  "company": "Taskdesk",
  "role": "Software Engineer",
  "location": "REMOTE",
  "source": "HN Dec 2026",
  "url": "https://taskdesk.dev/careers",
  "emails": ["hiring@taskdesk.dev"]
}
```

## 9. Handling Duplicate Companies

1. A single startup often posts multiple roles (e.g. `Full Stack Engineer` and `Founding Engineer`).
2. For **job applications**: You may apply to up to 2 distinct, relevant roles at the same startup if both match the user's stack.
3. For **cold emails**: Never send more than 1 cold email to the same company/founder email address. Always deduplicate against `TRACK.md` and `EMAILS.md` first.

## 10. Customizing Filters for Non Engineering or Niche Roles

1. **Frontend only:** Match `/(react|next\.js|vue|angular|typescript|tailwind|frontend|ui engineer)/i` and exclude `/(backend only|rust|embedded|devops)/i`.
2. **Backend only:** Match `/(node\.js|python|fastapi|go|rust|postgres|postgresql|redis|backend|distributed)/i`.
3. **AI / Agent Engineering:** Match `/(ai engineer|llm|rag|mcp|agent|tool.?calling|openai|anthropic)/i`.
4. **Support / Solutions / Forward Deployed:** Match `/(support engineer|solutions engineer|forward deployed|fde|technical account|customer engineer)/i`.

## 11. Verifying Role Freshness

1. On HN *Who is hiring?*, check the comment timestamp or top of the comment for `FILLED`, `CLOSED`, or `APPLICATIONS CLOSED` and skip immediately:
   ```js
   if (/APPLICATIONS CLOSED|position has been filled/i.test(text)) continue;
   ```
2. On Wellfound, always sort by **Most recent** (`Posted today`, `Posted this week`, `Posted 2 weeks ago`) and skip listings older than 1 month when fresher ones are available.

## 12. Combining `research-jobs.md` with `research-emails.md`

1. When scraping HN *Who is hiring?* comments, extract both `urls` and `emails` in the same pass so you do not have to visit the thread twice.
2. If a startup lists both a `/careers` URL and a founder email, do both: apply on `/careers` AND send a short cold email referencing the application.
3. Log the application under `Job Applications` in `TRACK.md` and the cold email under `Cold Emails` in `TRACK.md`.

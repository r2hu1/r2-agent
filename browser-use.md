# Browser Control via `ardia` CLI

`ardia repl` drives the user's running Ardia browser with a persistent Playwright style JavaScript REPL, warm daemon, saved logins, and cookies. Always prefer `ardia repl` over `ardia browse` for multi step workflows.

## 1. Session & Timeout Management

1. Pack multi step loops into a single `ardia repl` call instead of running one shell command per click.
2. Default `ardia repl` timeout is 90 seconds. Always pass `--timeout 3m` for 6 to 8 Gmail sends, or `--timeout 5m` for 15 to 25 job applications.
3. If a script times out, local variables are lost, but the global `state` object persists across calls. Push completed items into `state` as you go:
   ```js
   state.applied = state.applied || [];
   state.applied.push({ url, title });
   ```
4. Use `ardia repl --reset` whenever the REPL scope is corrupted, stuck on a closed tab, or after switching away from an extension tab.
5. Use `ardia repl --close` on one shot scripts, or call `await closeTabs()` at the end of a multi call session to close every tab opened by the agent.

## 2. Tab Management

1. `openTab(url)` opens a new tab and returns a target bound `Page` handle.
2. `openTabs([u1, u2])` opens multiple tabs in parallel. Avoid opening more than 3 or 4 heavy SPAs simultaneously.
3. `closeTab(p)` closes a tab opened by `openTab` (and only detaches borrowed user tabs).
4. `listTabs()` lists tabs in the current REPL session.
5. `ardia windows` lists all open browser windows and tabs from the shell.
6. Never close or navigate the user's own active tab unless explicitly instructed.

## 3. Handling `policy_refused` and `uBO blank`

1. Symptom: `ardia browse open` or `openTab` fails with:
   `Target.attachToTarget is needed, which this Ardia allows for the ardia command, but not on that target...`
2. Diagnosis: Run `ardia browse tab`. If it only shows a `chrome-extension://` page (such as `uBO blank`), Ardia blocks `Target.attachToTarget` on extension pages.
3. Fix:
   1. Ask the user to click any normal `https://` tab in their Ardia window (or open a new tab and navigate to `https://mail.google.com`).
   2. Run `ardia repl --reset` to rebind the REPL to the normal window.

## 4. Reading & Inspecting Pages

1. `await snapshot(p, { interactive: true })` returns `{ tree, diff, text }` with `@eN` refs for buttons, links, inputs, and dialogs.
2. `await p.read()` returns clean readable text with navigation chrome folded.
3. `await p.form()` returns every form field with its `ref`, `label`, `type`, `value`, `required`, `disabled`, `<select>` options, and submit buttons. Call `p.form()` once before filling any unfamiliar career form.
4. `await p.evaluate(fn, ...args)` runs arbitrary DOM extraction inside the page context (ideal for scraping HN comments, job cards, and email addresses).

## 5. Interacting Safely

1. Actions (`p.click`, `p.fill`, `p.select`, `p.goto`) automatically wait for the page to settle. Only add short `p.wait(1000)` calls after SPA modal transitions or infinite scroll triggers.
2. Always check `isEnabled()` before clicking a Submit or Send button:
   ```js
   const btn = p.getByRole('button', { name: /Send|Submit/i }).first();
   if (await btn.count() > 0 && await btn.isEnabled()) {
     await btn.click();
   }
   ```
3. Wrap every item in a batch loop with `try { ... } catch (e) {}` so one stale ref, closed job, or extra required field never aborts the rest of the batch.
4. If an element is covered by an overlay or modal, press `Escape` (`await p.press('Escape')`) or snapshot again to interact with the dialog on top.

## 6. Bypassing Native `window.confirm()` Dialogs

1. Clicking Delete or Remove on sites like Wellfound triggers a native JS `confirm("Are you sure?")` dialog that freezes the page until answered.
2. Override `window.confirm` in the page context before clicking:
   ```js
   await p.evaluate(() => { window.confirm = () => true; });
   await p.getByText(/delete|remove/i).first().click();
   await p.wait(1500);
   ```

## 7. File Uploads (Resumes & CVs)

1. Prefer setting `<input type="file">` directly over clicking custom upload buttons:
   ```js
   await p.locator('input[type="file"]').first().setInputFiles('/abs/path/to/resume.pdf');
   ```
2. If a page has multiple file inputs (for example, profile photo + resume PDF), filter by `accept`:
   ```js
   const pdfInput = p.locator('input[type="file"][accept*="pdf"]');
   if (await pdfInput.count() > 0) {
     await pdfInput.first().setInputFiles('/abs/path/to/resume.pdf');
   }
   ```
3. On Naukri, target `#attachCV`. On Indeed, click `Open resume options` -> `Replace file` -> `Replace resume` to reveal the `<input type="file">`, then call `upload('input[type="file"]', '/abs/path/resume.pdf')`.
4. Always wait 2 to 3 seconds after upload and verify the page text updates (e.g. `Review your resume`, `Uploaded`, or `Profile last updated - Today`).

## 8. Working with Forms & Dropdowns

1. Always call `const form = await p.form()` before interacting with an unfamiliar career form. It returns every field's `ref`, `label`, `type`, `value`, `required`, and `<select>` options.
2. For standard `<select>` elements, use `await p.select(ref, value)`.
3. For custom searchable comboboxes (such as Naukri's `Joining year`, `Joining month`, or `Notice period`):
   1. Click the combobox ref.
   2. Click the exact option text (`await p.getByText('2026', { exact: true }).first().click()`).
   3. If a dropdown is covered by an overlay div (`covered` error), press `Escape` or use `await p.keyboard.press('ArrowDown'); await p.keyboard.press('Enter');`.
4. For radio groups, click the label or radio ref directly (`await p.getByLabel('Yes').check()`).

## 9. Snapshot Diffing & Stale Refs

1. `snapshot(p, { interactive: true })` automatically diffs against the previous snapshot on that tab and prints only changes when `.diff` is present.
2. If an action fails with `stale_ref` or `ref_drifted`, the DOM re rendered (for example, a modal opened or closed). Call `await snapshot(p, { interactive: true })` again and use the new `@eN` refs.
3. Prefer Playwright semantic locators (`p.getByRole('button', { name: 'Save' })`, `p.getByLabel('Your bio')`) inside loops because they do not go stale across page navigations.

## 10. Debugging & Recovery

1. **Exit code 2:** Ardia is not running or not reachable on the expected port. Inform the user to start Ardia.
2. **`borrowed_tab` error:** You tried to navigate the user's own active tab. Open a new tab with `openTab(url)` instead.
3. **`dialog_blocked` error:** A JS `alert` or `confirm` dialog is open. Answer it with `ardia browse dialog accept` or `ardia browse dialog dismiss`, and override `window.confirm = () => true` before future clicks.
4. **Network / SPA loading:** If `p.read()` returns `Hold on, loading page...`, add `await p.wait(3000)` or `await p.waitForSelector('main')` before reading.

## 11. Complete Session Template

```js
// Run with: ardia repl --timeout 5m --close <<'EOF'
const p = await openTab('https://example.com');
await p.wait(2000);
try {
  // Perform batched work here
  state.done = (state.done || 0) + 1;
} finally {
  await closeTabs();
}
return { done: state.done };
// EOF
```

## 12. Quick `ardia browse` One Liners

Use `ardia browse` only for quick, single read only checks outside of a REPL loop:

```sh
ardia browse tab                 # List active tabs and their IDs
ardia browse here --read         # Read the currently focused tab
ardia browse dialog accept       # Accept an open JS alert/confirm dialog
ardia browse dialog dismiss      # Dismiss an open JS alert/confirm dialog
ardia browse screenshot --annotate # Capture annotated screenshot for debugging overlays
```

## 13. Troubleshooting Checklist

1. **`policy_refused` on `openTab`:** User is focused on a `chrome-extension://` tab. Ask them to click a normal `https://` tab, then run `ardia repl --reset`.
2. **`stale_ref` or `ref_drifted`:** DOM changed after a modal or dropdown opened. Re run `snapshot(p, { interactive: true })` or use semantic locators (`getByRole`, `getByLabel`).
3. **`disabled` on Submit/Send:** A required form field is empty or a recipient chip in Gmail was not confirmed with `Enter`.
4. **90s timeout hit:** Reduce batch size to 6 to 8 emails or 15 applications and pass `--timeout 3m` or `--timeout 5m`.

## 14. Performance & Reliability Best Practices

1. **Avoid unnecessary `wait()` calls:** `goto`, `click`, `fill`, and `select` already wait for the page to settle. Only add `wait(1000)` after SPA modal opens or infinite scroll triggers.
2. **Use `read()` for verification, `evaluate()` for extraction:** `p.read()` is ideal for checking `Applied` or `Profile last updated` text; `p.evaluate()` is fastest for extracting dozens of links or emails in one round trip.
3. **Always close what you open:** Never leave 20+ background tabs open in the user's Ardia window. Reuse a single tab (`await tab.goto(nextUrl)`) inside loops and call `await closeTabs()` at the end.

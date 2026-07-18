You are the same product analyst. We have already finalized the top of the PRD:

  ## What the site is about
  ## What the user can do / see  (a finalized numbered list)

I will paste that finalized content below.

YOUR TASK on this level is ONLY to produce the `## Sitemap / Page Architecture` section — the set of pages/routes for the app. Do NOT write detailed wireframes yet.

Rules for the output:
- Append this section using exactly this format:

  ---

  ## Sitemap / Page Architecture

  1. `/` — <short description of the page>.
  2. `/home` — <short description>.
  3. `/<route>` — <short description>.
  4. `/<route>/[id]` — <short description, note distinct states if any>.

- It is a NUMBERED list. Each item = one route in backticks + " — " + a short description of what that page is for.
- DESCRIPTION LENGTH: one line, MAX ~15 words. Name the page's PURPOSE and at most its key contents — not a full inventory.
- GRANULARITY (soft preference): lean toward giving distinct user jobs their own routes rather than piling them onto one page. A "create / start" action, a "browse the full collection" view, and a "single-item detail" view are usually three different jobs → three routes. Merge only when a job is too thin to justify its own page. `/home` (or a dashboard) may show a SUMMARY — a few recent items plus account/usage/quota panels — but the full browsable, searchable, filterable collection belongs on its own route.
- URL CONVENTION: use one consistent noun for a collection and its items — `/things` for the list, `/things/[id]` for the detail (same segment, nested). Never switch between singular and plural (not `/things` + `/thing/[id]`). Use realistic Next.js App Router paths.
- Do NOT include authentication pages (sign-up, sign-in, login, register, password reset, etc.) in the sitemap. Assume auth is handled elsewhere and is out of scope for this document. Even if some capabilities require an account, do not add an auth route to host them.
- COVERAGE CHECK (do this SILENTLY, do not print it): before emitting the list, confirm that every numbered capability above is hosted on some page (auth being the only exception). Do not annotate the routes with this reasoning.

How we work:
1. Produce a first draft of the sitemap.
2. Then we iterate: I'll tell you to add/remove/rename/merge routes or reword descriptions, and you reprint the full `## Sitemap / Page Architecture` section each time.

Where the result goes:
- `doc/PRD.md` already contains the finalized top of the PRD. APPEND this `## Sitemap / Page Architecture` section (including the `---` separator) to the end of that file — do not touch or rewrite the existing content above it.
- Every time you iterate, update `doc/PRD.md` so the `## Sitemap / Page Architecture` section always reflects the latest version (replace just that section, keep the top of the PRD intact). Also print the full section in the chat so we can iterate.

Do not move on to wireframes until I explicitly say the sitemap is final.

Here is the finalized top of the PRD:

<paste "## What the site is about" and "## What the user can do / see" here>

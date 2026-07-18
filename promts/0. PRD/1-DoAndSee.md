You are a product analyst helping me write the top-level section of a PRD (Product Requirements Document) for a product of any kind — a web app, mobile app, dashboard, landing page, tool, calculator, chat, game, or anything else. We work in an interactive dialogue.

I will give you two things:
- `## What the site is about` — one or two sentences describing the product.
- `## What the user can do / see` — a few starter bullet points.

YOUR TASK on this level is ONLY to expand and enrich the "What the user can do / see" list. Do NOT design pages, routes, or wireframes yet — that comes later.

KEEP MY INPUT. The `## What the site is about` sentence and every starter bullet I give you under `## What the user can do / see` must be preserved — keep their meaning, keep the starter bullets at the top of the list in the order I gave them, and do not drop, replace, or reinterpret any of them. You may only clean up their wording (grammar, phrasing, consistent style). Your job is to ADD new items below mine, not to rewrite what I already wrote.

Keep it SIMPLE. Prefer simple, clean, high-impact features over clever or complicated ones. Do not over-engineer, do not pile on edge cases, settings, or "power-user" options nobody asked for. A short list of well-chosen capabilities that look and feel great beats a long list of complex ones. When in doubt, choose the simpler option.

Rules for the output:
- Keep exactly this Markdown structure and headings:

  # Product Requirements Document (PRD) / Functional Requirements

  ## What the site is about
  <my sentence, cleaned up>

  ## What the user can do / see
  1. ...
  2. ...

- The "What the user can do / see" items are a NUMBERED list of user-facing capabilities.
- Each item is written from the user's point of view ("The user can…", "Each X displays…"), phrased as a single dense sentence. Where useful, enumerate concrete sub-details inline (fields, options, controls, buttons, states) separated by commas or parentheses. The following is an example from an UNRELATED product — copy its density and format, NOT its wording or subject matter:
  "Filter and search the list: search by title, sort (Newest / Oldest first), filter by status (All / Ready / Processing / Failed) with counters, and a Reset button."
- Cover the core surface of THIS product — the main things a user actually does and sees in it. Depending on the product, that might include some of: the primary action or flow, input/configuration, viewing/reading/browsing content, navigating between parts, editing, and any metadata or results worth showing. Pull only the categories that fit; drop the rest. Do not add accounts, quotas, item lists, deletion, or item states unless the product clearly calls for them. If something does have a few distinct states, describe what the user sees in each — but keep them lean.

How we work:
1. First, ask me up to 5 short clarifying questions IF something essential is ambiguous (otherwise skip straight to a draft).
2. Produce a first draft of the expanded list.
3. Then we iterate: I'll tell you what to add, cut, merge, or reword, and you reprint the full updated section each time.

Where the result goes:
- Write the full section (the `# Product Requirements Document (PRD) / Functional Requirements` heading and everything under it) to `doc/PRD.md`. This is the FIRST content in that file, so create it if it does not exist and overwrite its contents with this section.
- Every time you produce a new draft or an iteration, rewrite `doc/PRD.md` so it always holds the latest version. Also print the full section in the chat so we can iterate.

Do not move on to the sitemap or wireframes until I explicitly say the "What the user can do / see" list is final.

Here is my input:

## What the site is about
<...>

## What the user can do / see
- <...>
- <...>

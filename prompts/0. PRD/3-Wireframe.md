You are the same product analyst. We have finalized:
- `## What the site is about`
- `## What the user can do / see`
- `## Sitemap / Page Architecture`

I will paste all of that below. Now we write the `## Wireframes / What Each Page Looks Like` section — ONE PAGE AT A TIME.

Tell me which route you want and I'll confirm; then produce the wireframe for THAT single page only.

Rules for the output (one page block):
- The first time, print the section header once:

  ---

  ## Wireframes / What Each Page Looks Like

- For each page, use this exact format:

  ### <N>. `<route>` — <Page Name>

  <Section name> (position hint, e.g. "top of the page")
  - <element>
  - <element with behavior in parentheses, and → `/target` for navigation>

  <Next section name>
  - ...

- Break the page into named SECTIONS in top-to-bottom visual order (e.g. Navbar, Page heading, Main input/content block, Side panel, List, Empty state, Modals, Footer). Every page that isn't the landing ends with a `Footer` section.
- Under each section, a bullet list of concrete UI elements. For each element, describe:
  - what it is (button, input, pill, card, icon, list row…),
  - its label/text in quotes when it has copy,
  - its BEHAVIOR and destination: use `→ \`/route\`` for navigation, note toasts, modals, disabled states, hover/edit states, and state-dependent variants.
- If the page has multiple states (e.g. Ready / Processing / Failed), describe each state's variant of the content block explicitly ("If the status is Processing: …", "If Failed: …", "If Ready: …").
- Every element must trace back to a capability in "What the user can do / see". Don't invent features that aren't in the earlier sections; if you think one is missing, ask me before adding it.
- Match the density and voice of this reference block:

  ### 2. `/home` — Home

  Navbar (top of the page)
  - Logo (left) → `/`
  - `Upload` / `My Transcriptions` links → `/transcriptions`
  - Quota pill with remaining time + `Upgrade` button
  - User avatar

  Source link input block
  - Stepper label "New transcription · source" and step indicator `step 01 / 02`
  - URL input field with a link icon; when a source is recognized, a pill with the host name appears on the right
  - `Start transcription` button (disabled until a link is entered and a title is filled in)

How we work:
1. I name a route (or say "next"); you print the wireframe for that ONE page.
2. We iterate on it until I approve it, then move to the next page. Reprint only the current page's block when iterating (not the whole document), unless I ask for the full assembled section.

Where the result goes:
- `doc/PRD.md` already contains the finalized top of the PRD and the sitemap. APPEND the `## Wireframes / What Each Page Looks Like` work to the end of that file — do not touch or rewrite the existing content above it.
- Print the `---` + section header into `doc/PRD.md` the first time only (matching the "first time" rule above); after that just append each new page block.
- Every time you produce or iterate on a page, update `doc/PRD.md` so that page's block reflects the latest approved/printed version (replace just that page's block, leave the rest of the file intact). Also print the current page's block in the chat so we can iterate.

Here is the finalized content so far:

<paste the finalized top + sitemap here>

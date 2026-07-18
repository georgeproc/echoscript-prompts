# Prompt: Implement design in Next.js

I'm making a website, here is the PRD: `doc/PRD.md`

A user mocked up designs in HTML/CSS/JS using an AI design tool, then exported bundle (design) so a coding agent can implement the designs for real.

## What you should do — IMPORTANT

**Find all files in design folder `design/` and read it top to bottom.** Then **follow its imports**: open every file it pulls in (shared components, CSS, scripts) so you understand how the pieces fit together before you start implementing.

**If anything is ambiguous, ask the user to confirm before you start implementing.** It's much cheaper to clarify scope up front than to build the wrong thing.

## About the design files

The design medium is **HTML/CSS/JS** — these are prototypes, not production code. Your job is to **recreate them pixel-perfectly** in whatever technology makes sense for the target codebase (NextJS). Match the visual output; don't copy the prototype's internal structure unless it happens to fit.

**Don't render these files in a browser or take screenshots unless the user asks you to.** Everything you need — dimensions, colors, layout rules — is spelled out in the source. Read the HTML and CSS directly; a screenshot won't tell you anything they don't.

## Libraries

- **Styles** — use **Tailwind v4** only.
- **State management** — use **Zustand** for shared/global state.
- **Animations** — use **Framer Motion** for complex effects and page transitions, and built-in Tailwind classes (transition, duration, hover:scale, etc.) for simple hover and fade effects. Custom @keyframes in globals.css for looping or design-specific animations taken from the design source.
- **Pop-up notifications** (e.g. on errors or after user actions) — use **sonner** for toasts. Install it with `npm i sonner`.
- **Modals / dialogs** — use **@radix-ui/react-dialog** (with **@radix-ui/react-visually-hidden** for accessible hidden labels).
- **Animated numbers / counters** — use **@number-flow/react**.

Don't write custom code if one of these libraries already solves it.

## Important rules

1. Read CLAUDE.md first and follow all its rules — folder structure, component placement, state management and types (`lib/types/`). Keep components small and reusable — if an element repeats 2+ times, extract it into a separate component.
2. Take colors and fonts strictly from the design, don't invent your own. Don't add anything that isn't in the design. It's crucial to make all styles, markup, buttons, and absolutely all elements and page layouts identical to the design. This is the most important thing.
3. Ensure navigation between all pages as shown in the design.
4. Responsive layout — port the existing media queries from the design. The design source already contains responsive HTML/CSS with media queries for different screen sizes. Your job is to faithfully translate those breakpoints into Tailwind's responsive prefixes — do not invent new breakpoints and do not skip mobile/tablet styles. Always use Tailwind's default breakpoints, never custom ones:
   - sm — 640px
   - md — 768px
   - lg — 1024px
   - xl — 1280px
   - 2xl — 1536px

   If the design uses a breakpoint that doesn't exactly match, snap to the nearest Tailwind breakpoint.
5. Implement a Next.js application based on the design in the design folder — layout only in .tsx files, no backend or business logic. Hardcode data as mocks, kept in `lib/mocks/`.
6. Copy all images and assets from the design/assets folder directly into the project and reference them from there.
7. If the PRD and the design conflict or differ — for example, the PRD describes a feature or element that isn't in the design, or the design shows something the PRD doesn't mention — do not guess. Stop and ask the user, clearly describing the discrepancy and offering two explicit options: (A) follow the PRD, or (B) follow the design. Wait for confirmation before proceeding.
8. Ask if anything is unclear.
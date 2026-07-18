# Prompt: Make the website fully responsive

Make the entire website fully responsive for mobile devices.

**Breakpoints to use:**
- sm — 640px
- md — 768px
- lg — 1024px
- xl — 1280px
- 2xl — 1536px

**What to do:**

Layout & Structure
1. Adapt all layouts from multi-column to single-column on mobile where needed.
2. All touch targets (buttons, links, inputs) must be at least 44×44px.
3. No horizontal scrolling on any screen size — everything must fit within the viewport.
4. Sticky header should remain usable on small screens (compact height).

Navigation
5. Replace the desktop nav with a mobile hamburger menu (below md — 768px). On md (768px) and above, show the standard horizontal navigation. The mobile menu should open as a full-width drawer or dropdown, and close when a link is clicked or the backdrop is tapped.

Typography & Spacing
6. Scale down font sizes on mobile (e.g. headings from text-4xl to text-2xl). Use fluid sizing where possible.
7. Reduce paddings and margins on mobile — don't let sections feel cramped but don't waste vertical space either.

Images & Media
8. Images should scale down proportionally on mobile. Use w-full with object-cover and cap height where appropriate.
9. If there are side-by-side image+text blocks, stack them vertically on mobile.

Forms & Inputs
10. Inputs, selects, and textareas should be full-width on mobile.
11. Font size on inputs must be at least 16px to prevent iOS auto-zoom.

Tables
12. If there are any tables, make them horizontally scrollable on mobile (overflow-x-auto wrapper) or convert to card-based layout.

Testing
13. After changes, verify each page/section at 375px (iPhone SE), 390px (iPhone 14), and 768px (iPad) widths.

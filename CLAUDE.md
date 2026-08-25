# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Critical: Next.js version

This repo runs **Next.js 16.2.6 with React 19.2**. APIs, conventions, and file layout differ from older Next.js versions your training data may reflect. Before writing or modifying anything that touches Next.js APIs (routing, `layout.tsx`, `next.config.ts`, `Image`, server components, caching, fetching, params/searchParams, middleware, etc.), consult `node_modules/next/dist/docs/` for the current behavior. Heed deprecation notices.

Tailwind CSS v4 is in use (via `@tailwindcss/postcss`), not v3 — directives and config differ.

## Commands

- `npm run dev` — start the dev server
- `npm run build` — production build
- `npm run start` — run the production build
- `npm run lint` — ESLint (flat config in `eslint.config.mjs`, extending `eslint-config-next` core-web-vitals + typescript)

There is no test runner configured.

## Path alias

`@/*` resolves to the project root (see `tsconfig.json`). Import as `@/components/ui/Chip`, `@/lib/foo`, etc.

## Notes

- `design/` at repo root is design material, not part of the Next.js build.

## Libraries over custom logic

**Do NOT write custom code if a library already solves it.** This is a hard rule, not a suggestion.

Before implementing anything — burger menu, modal, drag-and-drop, dropdown, tooltip, carousel, form validation, tabs, accordion, toast, animation, or anything else — stop and check npm first. If a well-maintained library exists, propose it and wait for approval. Writing a custom implementation when a library is available is always wrong.

## State management

When state needs to be shared between components, persisted, or lifted above a single component's `useState`, use **Zustand**. Reach for it from the start of the project — do not begin with `useState` + prop drilling or Context and plan to migrate later. Do not propose alternatives (Redux, Jotai, etc.) without approval.

Purely local UI state (toggles, input values, hover, etc.) that lives in a single component should stay in `useState` — Zustand is for shared/global state, not a replacement for every hook.

## UI conventions

- Any clickable element (`<button>`, `<a>` acting as a button, or a `div`/`span` with an `onClick`) must include the Tailwind `cursor-pointer` class. The dropzone and other containers set non-default cursors (`cursor-copy`, etc.) which inherit into children, so without an explicit `cursor-pointer` the affordance is lost.

## Folder structure (enforced)

The folder rules in [AGENTS.md](AGENTS.md) (imported above) are strict — re-read them before adding a file.

This project follows a strict folder structure. Always respect it:

- `app/` — routing layer. Contains page.tsx, layout.tsx, and Next.js config files.
  Simple local state, data fetching, and page-level logic are acceptable here.
  Avoid putting large or reusable components directly inside app/.
  - `app/api/<caller>/webhooks/` — one Route Handler per external caller (the external
    system: stripe, elevenlabs, clerk, …):
    - `route.ts` — the handler.
    - `schema.ts` — all Zod payload/metadata schemas plus the types inferred from them.

- `components/ui/` — shared components reused across multiple pages (buttons, chips, inputs, etc).
- `components/<page-name>/` — components used only on a specific page. Folder name matches the route (e.g. components/home/ for the /home route).

- `lib/` — non-UI code: utilities, helper functions, custom hooks, domain types, Zustand stores, and the Supabase clients.
  - `lib/stores/`. Zustand stores for shared/global state (see "State management" above). UI-only types (filters, sort orders, button labels) live alongside the store that uses them.
  - `lib/supabase/`. Supabase client factories and generated DB types.
    - `server.ts` — server client (`createServerSupabaseClient`), `server-only`.
    - `admin.ts` — service-role client (`createAdminSupabaseClient`), bypasses RLS, `server-only`.
    - `database.types.ts` — generated `Database` types, do not edit by hand.
    - `db/<table>/` — data access, one folder per table:
      - `queries.ts` — reads, `import "server-only"`.
      - `actions.ts` — mutations, `"use server"`.
      - `mappers.ts` — DB row → domain type.
      - `schema.ts` — Zod schemas for validating/parsing inputs (e.g. `searchParams`, filter/sort params) plus the types inferred from them.
  - `lib/types/`. Domain types live here. The rule: **if a value can come from the DB, it's domain (put it in `lib/types/`). If a value exists only for the sake of the UI ("all", button labels), it's UI — keep it in the Zustand store (`lib/stores/`) or the component.**
  - `lib/utils/`. Put standalone helper utilities here.

- `public/images/<page-name>/` — images for a specific page, referenced by URL path (e.g. /images/home/player.png).
- `public/icons/` — favicon and icon files.

When adding a new file, always place it in the correct folder based on these rules:
- If a component is used on more than one page — move it to `components/ui/`.
- If a piece of logic grows large or needs to be reused — extract it to `lib/`.
- Never define large reusable components inside `app/`.

project-name/
├── app/                          # Routing only — no components
│   ├── layout.tsx
│   ├── page.tsx                  # Route: /
│   ├── home/
│   │   └── page.tsx              # Route: /home
│   ├── api/                      # Route Handlers (HTTP endpoints)
│   │   └── <caller>/             # External system: stripe, elevenlabs, clerk, …
│   │       └── webhooks/
│   │           ├── route.ts      # The handler
│   │           └── schema.ts     # All Zod schemas + inferred types
│   ├── globals.css
│   └── favicon.ico
│
├── components/                   # All components
│   ├── ui/                       # Shared, reusable across pages
│   │   ├── Chip.tsx
│   │   ├── StatusPill.tsx
│   │   ├── Waveform.tsx
│   │   └── Logo.tsx
│   │
│   ├── landing/                  # Components used only on /
│   │   └── ...
│   │
│   └── home/                     # Components used only on /home
│       └── ...
│
├── lib/                          # Utilities, helpers, custom hooks
│   ├── stores/                   # Zustand stores
│   ├── supabase/                 # Supabase client factories + generated DB types
│   │   ├── server.ts             # Server client
│   │   ├── admin.ts              # Service-role client — bypasses RLS
│   │   ├── database.types.ts     # Generated Database types (do not edit)
│   │   └── db/<table>/           # One folder per table
│   │       ├── queries.ts        # Reads — import "server-only"
│   │       ├── actions.ts        # Mutations — "use server"
│   │       ├── mappers.ts        # DB row → domain type
│   │       └── schema.ts         # Zod schemas + inferred types (input validation/parsing)
│   ├── types/                    # Domain types (values that can come from the DB)
│   │   └── ... .ts
│   └── utils/                    # Standalone helper utilities
│
├── public/
│   ├── images/
│   │   ├── landing/              # Images used on /
│   │   └── home/                 # Images used on /home
│   └── icons/                    # Favicon and other icons
│
└── ...

## Server-side primitives (Next 16 + React 19)

Three tools, three jobs. Formulations match `node_modules/next/dist/docs/01-app/01-getting-started/{05,06,07,15}-*.md` — read those before changing this section.

| Primitive | Job | Caller |
|---|---|---|
| **Server Component** | Read data, render JSX | Framework, on navigation |
| **Server Function** / **Server Action** (`'use server'`) | Mutate data on user action | Our own client code (form, onClick, useEffect) |
| **Route Handler** (`app/**/route.ts`) | HTTP endpoint | Anyone — including external systems |

"Server Action" = Server Function used in a form action / formAction / startTransition. Under the hood it's always POST.

### Rules

- **Reading for render** → Server Component, `await` directly (fetch / ORM / Supabase / SQL). Reusable queries are plain async functions.
- **Mutations from UI** → Server Action. Re-check auth (`auth()`) and validate input inside — Server Functions are public POST endpoints, reachable by direct request. After the mutation: `revalidatePath` / `revalidateTag` / `refresh()` to surface fresh data, then optionally `redirect()` (call revalidate first — redirect throws).
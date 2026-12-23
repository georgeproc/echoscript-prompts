# Implement Supabase data access (actions, mappers queries, schema)

Go through the whole project and implement every read/write to Supabase using the
`@supabase/supabase-js` client (`lib/supabase/server.ts`).
Do not write raw SQL or `fetch` calls to the REST API — always go through the typed client.

The Supabase tables live in `doc/architecture.md`. Read it first and base the work on the tables defined there.

## Skills

Use the project skills in `.agents/skills/` instead of guessing — they are the source of truth for
their platforms, which change faster than training data:

- **`supabase`** — for anything touching Supabase.
- **`supabase-postgres-best-practices`** — when writing or shaping the queries in `queries.ts`
  (indexing, filtering, avoiding N+1, query performance).
- **`clerk-nextjs-patterns`** — for the auth side of the data access.

## Folder structure

One folder per DB table under `lib/supabase/db/`. 

```
lib/supabase/
├── server.ts              # server client (already exists)
├── database.types.ts      # generated DB types (do not edit by hand)
└── db/
    └── <table-name>/      # one folder per table in the DB
        ├── actions.ts        # mutations — `"use server"`
        ├── mappers.ts        # DB row → domain type
        ├── queries.ts        # reads — `import "server-only"`
        └── schema.ts         # Zod schemas (input validation) + inferred types
```

## queries.ts

- One file per table. Each query is a plain async function.
- Creates its own server client inside the function (`createServerSupabaseClient()` from
  `lib/supabase/server.ts`) — the client is **not** a parameter.
- Returns **domain types** (from `lib/types/`), never raw DB rows. Run rows through the mapper
  before returning.
- Keep functions small and focused (e.g. `getX`, `listX`, `createX`, `updateX`, `deleteX`).
- **Bound every `listX`.** Supabase caps results at ~1,000 rows by default, so an unbounded list
  silently truncates. Set an explicit `.range()` + deterministic order; for the pagination approach
  follow the **`supabase-postgres-best-practices`** skill.
- Handle the Supabase `error` per the **Error handling** section below — return a `Result`, never throw.
- **Don't take a parameter you don't need.** If a value (limit, page size, etc.) is the same at every call site, declare it as a `const` in `queries.ts` and use it — don't make it an argument. Only add a parameter when a caller really needs to vary it.
- **Few comments.** Comment only the non-obvious (a constraint, a gotcha, a *why*) — don't restate what the code already says.
- **Validate list inputs with Zod.** Any read that takes untrusted params (filter, sort, search, pagination) parses them with the table's `schema.ts` schema first — these come from the URL and may be malformed.

## actions.ts

- One file per table. Mutations only (`createX`, `updateX`, `deleteX`).
- Starts with `"use server"` — called by client components.
- `queries.ts` is reads only and starts with `import "server-only"` instead.
- **Validate input with Zod.** Parse the payload with the table's `schema.ts` schema before touching the DB. On a parse failure return a `Result` error; never trust the raw input.

## mappers.ts

- Converts DB row types (`Database['public']['Tables']['<table>']['Row']`) into the matching
  domain type in `lib/types/`.
- This is the only place where the shape difference between DB and domain lives (snake_case →
  camelCase, dropping internal columns, renaming, computed fields, etc.).
- Mapper functions take a DB row and return a domain object: `mapXRowToX(row): X`.
- If a domain type doesn't exist yet for a table, create it in `lib/types/` first, then map to it.
- The DB is the source of truth for **what data exists**; the domain type is the **app's** shape,
  not a copy of the row. Reconcile differences in the mapper — don't rewrite the domain type to
  mirror the table 1:1. Renamed/recased fields: map the name. Columns the domain type lacks: add
  and map them through. Derived/formatted fields computed from real columns (e.g. a formatted
  string built from a numeric column) stay on the domain type and are computed in the mapper — they
  have a backing column, so they're not invented. "Never invent fields" means never return a value
  with no source in the row.

## schema.ts

Per-table **Zod** schemas for every untrusted input — anything that arrives from outside the server
(URL `searchParams`, form/action payloads) — together with the types inferred from them (`z.infer`).

Define the validation rules **once, here**, and parse against them in `queries.ts` and `actions.ts`.
Don't re-check the same fields by hand at the call site: one schema per input means the rules can't
drift or fall out of sync between callers.

- **List inputs** (filter, sort, search, pagination): use `.catch(<default>)` per field so malformed
  or missing URL params fall back to a safe default instead of throwing.
- **Write inputs**: encode the real rules — `.trim()`, `.min(1)` for required text, sane `.max()`,
  enums, formats. The DB columns / `doc/architecture.md` are the source of truth.
- Export the inferred types (`z.infer`) and reuse them as the param types in `queries.ts` /
  `actions.ts` — don't hand-write a parallel type that can drift.

## Lists: filter, sort, search, paginate on the server

Filtering, sorting, search, and pagination are **database operations** — do them in the query
(Supabase `.eq()`/`.ilike()`/`.order()`/`.range()`), never in the component. Don't fetch the whole
table and `.filter()`/`.sort()`/`.slice()` it in React: the client only ever holds the current page,
not the full dataset.

- **The URL is the source of truth** for list state — keep the active filter, sort, search term, and
  page/cursor in the query string (`searchParams`). Shareable,
  refresh-safe, back-button-correct. Parse them through the `schema.ts` list schema on the server.
- **Debounce search input** with **`use-debounce`** — don't fire a request per keystroke, and don't
  hand-roll a `setTimeout` debounce.

## Where queries are called from

Follow the server-side primitive rules in `CLAUDE.md`

## Error handling

Every query returns a `Result` — never throw, never let a raw Supabase error reach the UI.

- Define one shared type in `lib/types/errors.ts` and reuse it everywhere: `type Result<T = void> = { data: T; error: null } | { data: null; error: string }`. For mutations with nothing to return (`delete`, `update`), use `Result<void>` (or just `Result`) and return `{ data: undefined, error: null }` on success — the `T = void` default makes the success branch line up.
- In each query, wrap the Supabase call in its own `try/catch` (no shared helper — keep it inline per query).
- On the Supabase `error` (or a caught exception): `console.error(...)` the **original** error, then
  return `{ data: null, error: <short user-facing message> }`. The `console.error` is what shows up in
  the host's server logs (e.g. Vercel Runtime Logs); the original error never leaves the server.
- The `error` string returned to the caller is safe, human-readable text — never the raw DB/Postgres error.
- **`error: null` is not "found".** Distinguish a failed query from a successful-but-empty one in the
  `data`, not the `error`: a `getX` returns `Result<T | null>` (no row → `{ data: null, error: null }`),
  a `listX` returns `Result<T[]>` (no rows → `{ data: [], error: null }`). A non-empty `error` means
  the query itself failed — never use it to signal "not found".

**Showing the error to the user** — use **sonner** for render errors; never render the raw error. In a
Server Action, return `{ error }` and let the client component fire the toast on the result. In a
Server Component, branch on both: `if (error)` render an inline error message; if there's no error but
`data` is empty (`null` from a `getX`, or `[]` from a `listX`), render nothing or an empty state —
don't redirect or call `notFound()`.

## Authorization — scope every query to the signed-in user

Every read and write must be authorized and scoped to the current user's id. A query that touches
another user's rows is a bug. Use the **`clerk-nextjs-patterns`** skill for the exact API.

- Each query reads auth from Clerk's `auth()` helper — it is **not** a parameter.
  Destructure both `isAuthenticated` and `userId`: `const { isAuthenticated, userId } = await auth();`.
- Guard with `isAuthenticated`, not `userId`: write `if (!isAuthenticated) return ...` before any DB
  call. Do **not** write `if (!userId)`.
- Filter every read by it (`.eq('user_id', userId)`) and scope every write (set `user_id` on
  insert; `.eq('user_id', userId)` on update/delete).
- RLS via the `accessToken` callback is the backstop, not a replacement — still filter explicitly.

> Webhooks (receiving POSTs from third-party services) are handled in a separate prompt. Do not add webhook Route Handlers here.

## Replace the mock data

The UI is currently fed by hard-coded mock modules (e.g. `lib/mock-*.ts`), not the database — so
there may be **zero** existing Supabase calls to reroute. The goal of this prompt is a working flow
on real queries, not just query files sitting unused.

- **Delete the mock data modules entirely.** Remove every import of them and replace each usage with
  a real query. Don't leave the mocks as a fallback or comment them out — delete them.
- Wire up the **whole flow** end to end so the UI renders real DB data: lists, detail pages, and any
  aggregates the mocks used to provide (counts, totals, formatted labels). Anything the mock exported
  must now come from a query + mapper, with aggregates derived in the query/mapper, not hard-coded.
- After this prompt, the app must build and the affected pages must read from Supabase.

## Steps

1. Read `doc/architecture.md` and list the tables.
2. For each table that the app uses, create `lib/supabase/db/<table>/{actions.ts,mappers.ts,queries.ts,schema.ts}`.
3. Make sure a domain type exists in `lib/types/` for each table; create it if missing.
4. Find every place the UI reads data — both existing Supabase calls and the mock modules — and
   route them through these queries. Delete the mock modules and wire the full flow to real DB data
   (see **Replace the mock data**).

## Examples

The shape every function follows. Names are placeholders — `<table>` is the DB table, `X` the
domain type. Keep the structure; swap in real columns and messages.

A query (`queries.ts`):

```ts
export async function getX(id: string): Promise<Result<X | null>> {
  try {
    const { isAuthenticated, userId } = await auth();
    if (!isAuthenticated) return { data: null, error: "You must be signed in." };

    // If the query takes untrusted params, validate them with the table's schema first.

    const supabase = createServerSupabaseClient();
    const { data, error } = await supabase
      .from("<table>")
      .select("*")
      .eq("user_id", userId) // scope to the signed-in user
      .eq("id", id)
      .maybeSingle();

    if (error) {
      console.error("getX failed:", error);
      return { data: null, error: "Couldn't load this item." };
    }

    return { data: data ? mapXRowToX(data) : null, error: null };
  } catch (err) {
    console.error("getX threw:", err);
    return { data: null, error: "Couldn't load this item." };
  }
}
```

A mutation (`actions.ts`):

```ts
export async function createX(input: CreateXInput): Promise<Result<X>> {
  try {
    const { isAuthenticated, userId } = await auth();
    if (!isAuthenticated) return { data: null, error: "You must be signed in." };

    // Validate the input with the table's schema before touching the DB.
    const parsed = createXSchema.safeParse(input);
    if (!parsed.success) return { data: null, error: parsed.error.issues[0].message };

    const supabase = createServerSupabaseClient();
    const { data, error } = await supabase
      .from("<table>")
      .insert({ user_id: userId, ...parsed.data }) // set user_id on insert
      .select("*")
      .single();

    if (error || !data) {
      console.error("createX failed:", error);
      return { data: null, error: "Couldn't create the item." };
    }

    revalidatePath("/items"); // surface fresh data after the mutation
    return { data: mapXRowToX(data), error: null };
  } catch (err) {
    console.error("createX threw:", err);
    return { data: null, error: "Couldn't create the item." };
  }
}
```

## Questions

If anything is unclear, ask before implementing — don't guess.


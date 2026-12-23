In `doc/architecture.md` (or the equivalent architecture file), add a section about Supabase.

Before writing — study the application. Walk through the project structure: routes, components, stores, mocks/fixtures, server code, already-written architecture sections. From this, derive: what entities the app actually stores, what fields they have, what state transitions exist, who writes, who reads, which external systems are involved. The data model must grow out of the real application, not from abstract examples.

I have authentication set up via Clerk. Below is a link to the documentation for the native Clerk + Supabase integration — open and read it before writing. Use it as a source of rules (how `user_id` defaults from `auth.jwt()->>'sub'`, how RLS policies are written via the `sub` claim, the `role: authenticated` requirement), but don't restate that documentation in the architecture — it's all already written there.

## Section structure — three subsections

### 1) `### Role in the system` — 2 short paragraphs

- First: in one or two sentences — what Supabase is in this system, what it stores.
- Second: what Supabase does not do. Here, explicitly: we don't duplicate users from Clerk (Clerk owns identity, we reference `sub` directly on rows). Then — things Supabase could store but in this app doesn't (media/files in an external service, cache elsewhere, etc.) — derive this from the app.
- No bullet lists like "backs page X, page Y…", no retelling of user flows.

### 2) `### Data schema` — the data model you design yourself for this application

- How many tables, what relations, what fields, what types, what defaults, what indexes — you decide, based on what you saw in the code. Don't invent entities for the future: only what the app actually uses now.
- Hard requirements from the Clerk integration: every table the user touches must have a column with the Clerk user id (`text`, `not null`, `default auth.jwt()->>'sub'`), and RLS must be enabled on the table. This is an integration requirement, not a preference.
- If the app has entities with a lifecycle (created in one state, then written to later — by another process, a webhook, a background job) — that must be reflected in field nullability and defaults. Group such fields with comments directly in the SQL by phase/source, not in prose.
- If the app has external systems that need a stable identifier from us (for callbacks, correlation, idempotency) — think about which field plays that role and pick its type/default accordingly.
- Pick indexes based on the real queries the UI makes (look at what the interface filters/sorts/paginates).
- Final artifact — one SQL block: `create type` (if enums are needed), `create table`, indexes, `enable row level security`. No prose explanation per column after the block — comments inside the SQL are enough.

### 3) `### RLS policies` — policies you derive from what actions a user should be allowed to perform on their own data (and what they shouldn't)

- All policies follow the Clerk docs template.
- If there are processes that write on behalf of the system rather than the user (webhooks, cron, background jobs) — at the end, in one or two sentences, describe how they bypass RLS (service-role key) and how they locate the right row. Without duplicating other architecture sections.


Clerk documentation: https://clerk.com/docs/guides/development/integrations/databases/supabase

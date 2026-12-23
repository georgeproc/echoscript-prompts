# Add the Supabase client for the Clerk integration

Authentication is handled by Clerk, which is configured as a third-party auth provider in Supabase.
The Clerk token is passed to Supabase through the `accessToken` callback.

Create one file. Type it with the `<Database>` generic from `lib/supabase/database.types.ts`.

## `lib/supabase/server.ts` — server client

For Server Components, Server Actions, and Route Handlers.

```ts
import "server-only";

import { auth } from "@clerk/nextjs/server";
import { createClient } from "@supabase/supabase-js";
import type { Database } from "./database.types";

export function createServerSupabaseClient() {
  return createClient<Database>(
    process.env.SUPABASE_URL!,
    process.env.SUPABASE_PUBLISHABLE_KEY!,
    {
      async accessToken() {
        return (await auth()).getToken();
      },
    },
  );
}
```

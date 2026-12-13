# Kiln

## Supabase setup

Kiln uses the Supabase browser client and the project's existing `public.kv`
table. Configure the Supabase project URL and **publishable** (or legacy anon)
key in `config.js` as `supabaseUrl` and `supabasePublishableKey`. The
publishable key is intended for browser use; never use a `service_role` or
other secret key here.

The existing `public.kv` table uses `path` (text), `owner` (UUID), `data`
(JSON/JSONB), and `updated_at` (timestamptz), with `path` as its unique
conflict key. Kiln stores each record's key in `path`, its JSON object in
`data`, and the authenticated user's ID in `owner`; user-specific records
have paths under `data/users/<user-id>/`. RLS policies remain responsible for
access control. Kiln does not create or alter the table or its policies.

Sign in from **Settings** with email and password. Supabase Auth email
confirmation settings apply to new accounts. Projects, saved models, and
settings are still saved in browser storage first; cloud sync runs when online
and retries on a later save or when **Sync now** is pressed.

Public feature paths are `games/<user-id>`, `reviews/<user-id>`,
`ratings/<user-id>`, and `profiles/<user-id>`. Discover queries games without
an owner filter, so cross-user results depend on the existing RLS select
policy allowing reads of other users' `games/<user-id>` rows. Live co-editing
uses Supabase Realtime channels and requires Realtime to be enabled for the
project; the project's channel access settings still apply.

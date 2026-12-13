# Kiln

## Supabase setup

Kiln uses the Supabase browser client and the project's existing `public.kv`
table. Configure the Supabase project URL and **publishable** (or legacy anon)
key in `config.js` as `supabaseUrl` and `supabasePublishableKey`. The
publishable key is intended for browser use; never use a `service_role` or
other secret key here.

The app expects `public.kv` to have `user_id` (UUID), `key` (text), and
`value` (JSON/JSONB) columns, with a unique constraint on `(user_id, key)`.
Enable RLS and retain policies that allow authenticated users to select,
insert, update, and delete only rows where `user_id = auth.uid()`. Kiln does
not create or alter the table or its policies.

Sign in from **Settings** with email and password. Supabase Auth email
confirmation settings apply to new accounts. Projects, saved models, and
settings are still saved in browser storage first; cloud sync runs when online
and retries on a later save or when **Sync now** is pressed.

Discover lists games visible to the current user's `public.kv` select policy.
For cross-user Discover, the existing RLS policy must also permit authenticated
reads of `games:%` rows. Live co-editing uses Supabase Realtime channels and
requires Realtime to be enabled for the project; the project's channel access
settings still apply.
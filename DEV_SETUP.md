# Local Development Database

This sets up a **local** Supabase stack on your machine — a full Postgres + Auth +
Storage copy of the app's backend, running in Docker — so you can develop and
test (including signing up multiple accounts to verify multi-account isolation)
**without ever touching the production database.**

Everything here runs locally. You do **not** need the production database password.

> Following this with Claude Code? You can hand it this file and ask it to run
> the steps. The only things you do by hand are installing Docker and clicking
> around the app.

---

## Prerequisites (install once)

- **Docker Desktop** — installed and **running** before any `supabase` command.
  https://docs.docker.com/desktop
- **Supabase CLI** — https://supabase.com/docs/guides/cli (check: `supabase --version`)
- **Node.js** + app deps — `npm install`

---

## 1. Start the local stack

From the repo root:

```bash
supabase start
```

First run pulls Docker images (a few minutes). When it finishes it prints a block
of URLs and keys — reprint it anytime with `supabase status`.

Starting automatically builds the schema from the baseline migrations:

| Migration | What it creates |
| --- | --- |
| `00000000000000_base_schema.sql` | All tables, triggers, functions (a snapshot of production's schema) |
| `00000000000001_local_storage_buckets.sql` | The `documents` + `backgrounds` storage buckets |
| `20261121000000_per_user_data.sql` | `user_id` on every table + owner-only RLS (each account sees only its own rows) |
| `20261121010000_per_user_files.sql` | Private buckets + per-user file policies (`<user id>/…` folders) |
| `20261121020000_drop_event_contacts.sql` | Drops the unused junction table |

You now have an empty local database with the app's current multi-account schema.

> The per-user migrations refuse to run only if there is **more than one** account
> (so existing data can't be assigned to the wrong person). On an empty local
> database there's nothing to assign, so they just apply.

---

## 2. Point the app at local

Edit `.env` in the repo root. Only two values change from production — grab them
from `supabase status`:

```bash
VITE_SUPABASE_URL=http://127.0.0.1:54321
VITE_SUPABASE_ANON_KEY=<the "Publishable" key from `supabase status`>

# Optional locally — only needed if you're testing these specific features:
VITE_GOOGLE_CLIENT_ID=
VITE_YOUTUBE_API_KEY=
```

> The local keys are shared defaults printed by the CLI — **not secret**, and the
> same every time. Keep your production `.env` values somewhere safe so you can
> switch back by swapping these two lines.

Then run the app and create a test account:

```bash
npm run dev
```

Email confirmation is **off** locally, so signup is instant — any email/password
works. (Any confirmation emails show up in Mailpit at http://127.0.0.1:54324,
never a real inbox.)

---

## 3. Check multi-account isolation

The per-user migrations are already applied (step 1), so any two accounts you
create are isolated from the start.

1. **Sign up a first account** and add some data (a company, a document, a
   background image).
2. **Sign up a second account.**
3. **Verify isolation:**
   - The second account sees **none** of the first account's data (companies,
     positions, contacts, etc.).
   - Upload a document and a background image on each account — neither account
     can see or open the other's files.
   - In the SQL editor, run the verification queries from **`REVIEW.md`**: every
     table should show exactly one policy with `user_id = auth.uid()`, no
     `true` / `auth_all` policies, and both buckets `public = false`.

> **Testing a migration against existing data?** To rehearse how a migration
> behaves on a database that already has rows (like production), make the
> migration file temporarily unappliable (e.g. move it out of
> `supabase/migrations/`), `supabase db reset`, sign up one account and add data,
> then paste the migration into the Studio SQL editor (http://127.0.0.1:54323).

> **Tip:** `supabase db reset` wipes the database and replays every migration,
> back to an empty schema. Repeat from step 1.

---

## Everyday commands

| Command | What it does |
| --- | --- |
| `supabase status` | Reprint local URLs + keys |
| `supabase stop` | Shut the stack down (keeps your local data) |
| `supabase db reset` | Wipe and rebuild from all migrations (fresh empty DB) |
| Studio → http://127.0.0.1:54323 | Browse tables + run SQL locally |

---

## Notes & gotchas

- **Switching local ⟷ prod** is just the two `.env` lines in step 2. Never point
  `npm run deploy` at local.
- **No production data is ever copied here.** The baseline is schema only — you
  create your own test data.
- **Google Calendar / YouTube** features need the real keys (and authorized
  origins) to work; leave them blank while testing everything else.
- If `supabase start` reports a migration failed or the schema is stale,
  `supabase db reset` rebuilds cleanly.
- The base schema is a point-in-time snapshot of production (captured 2026-11-21).
  If the production schema changes, re-capture it with
  `supabase db dump --schema public -f supabase/migrations/00000000000000_base_schema.sql`
  (requires production access — owner only).

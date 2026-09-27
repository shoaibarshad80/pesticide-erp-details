# Supabase Setup — Usman Traders POS

This folder contains everything needed to give the desktop POS **online access**
via Supabase while keeping the app **fully offline-capable**.

## How it works (Offline-First)

```
Desktop POS (SQLite = source of truth, always works offline)
        ⇅  SyncService: push outbox / pull changes (last-write-wins)
Supabase (Postgres = cloud mirror of all data)
        ↓
Web dashboard / reports — view your shop data online from anywhere
```

- The desktop app keeps using its local SQLite database (`erp-database.db`).
- Every local change is captured by triggers into a `sync_queue` outbox table
  (added by desktop migration `008_add_sync_support`).
- When internet is available, the queue is pushed to Supabase and remote changes
  are pulled back. When offline, everything stays local and syncs later.
- **Installing a new app version does not change your data** — migration 008
  only adds sync tables/triggers; existing records are untouched and uploaded
  to Supabase on the first sync.

## Setup steps

1. **Create a Supabase project** at https://supabase.com (free tier is enough).
2. **Run the schema:** open `schema.sql` and paste it into the Supabase
   Dashboard → **SQL Editor** → New query → Run. This creates all tables
   mirroring the local SQLite schema.
3. **Configure security (Row Level Security):** `schema.sql` ends with the RLS
   section. Run Option A (quick start, anon key has access) or Option B
   (recommended — requires Supabase Auth sign-in).
   ⚠️ Never use the `service_role` key in the desktop app — it bypasses RLS and
   can be extracted from the packaged EXE.
4. **Copy your credentials:** Dashboard → Project Settings → API:
   - `Project URL`
   - `anon` (public) key
   These will be entered in the app's Settings → Sync page (Phase 3, coming up).

## Key design decisions

| Decision | Why |
|---|---|
| SQLite stays the source of truth | POS must work with zero internet; no behavior change for cashiers |
| UUID primary keys everywhere | Two devices can create records offline with no ID collisions |
| `smallint` (0/1) instead of Postgres `boolean` | SQLite stores booleans as 0/1; keeping integers avoids conversion bugs |
| Dates stored as TEXT (`YYYY-MM-DD HH:MM:SS`) | Mirrors SQLite `datetime('now')` format exactly; lexicographic comparisons work for `updated_at > last_pull` pulls |
| Last-write-wins conflicts (newest `updated_at`) | Simple and correct for a POS; no manual conflict resolution UI needed |
| Soft deletes only | Sync never needs to reconcile hard-deleted rows |
| Push order follows FK dependencies | companies → categories → parties → products → batches → invoices → items → ledger/cash |

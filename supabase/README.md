# Supabase

The Supabase schema, RLS policies, Vercel Auth API, and deployment instructions
are in this folder:

- [`schema.sql`](./schema.sql) creates the cloud tables and role-aware RLS.
- [`SETUP.md`](./SETUP.md) covers Supabase Auth provisioning, environment
  variables, Vercel deployment, web sign-in, and Desktop sync.

The Desktop database remains usable offline. On first sync, Desktop pulls cloud
records before merging and uploading local records; later changes sync in both
directions. See [`SETUP.md`](./SETUP.md) for the required schema migration and
the first-sync behavior.

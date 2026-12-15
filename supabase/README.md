# Supabase

The Supabase schema, RLS policies, Vercel Auth API, and deployment instructions
are in this folder:

- [`schema.sql`](./schema.sql) creates the cloud tables and role-aware RLS.
- [`SETUP.md`](./SETUP.md) covers Supabase Auth provisioning, environment
  variables, Vercel deployment, web sign-in, and Desktop sync.

The Desktop database remains local and usable offline. Initial cloud bootstrap
uploads built-in demo records only; it never uploads all existing local
business data automatically.

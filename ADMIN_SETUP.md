# Wardah Smart Consultation — Production Setup

The public UI contains no demo accounts and no backend configuration controls.

## Required before real login works

Set these Vercel Environment Variables for **Production**:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Then run the SQL files in `supabase/schema.sql` and `supabase/seed.sql` in the Supabase SQL Editor, redeploy, and test Register/Login.

The Google Drive root folder configured by the project is:

`1uCA7VT14LvFZ69OppUMSjuaSKN6LGoRl`

The public application never exposes these setup controls to BA/SEL/TNDS users.

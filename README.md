# Wardah Smart Consultation — Production Web App

This package is rebuilt from the Wardah Smart Consultation SRS in the conversation and the uploaded `Wardah Smart Consultation System (2).xlsx` catalog. It intentionally contains **no demo accounts** and does not use localStorage as a multi-user database.

## What is included
- English + Indonesian UI
- Beauty Advisor UI: Home, Consultation, Guide/Compare, History, Profile
- SEL/TNDS UI: Dashboard, Product Management, User Management, Profile
- Real Supabase authentication and database integration
- Product catalog seeded from the Excel workbook (70 products)
- Product images mapped by Product ID
- Skin type decision matrix Q1-Q3 from the workbook
- Concern decision matrix Q4-Q5 from the workbook
- Routine recommendation with multiple products
- Cross-sell
- Selling points on recommendation cards
- Product comparison using available product fields only; no price field
- Consultation history with BA, store, customer and date
- Consultation Card PDF + PNG generation
- Optional Google Drive upload bridge using the supplied root folder ID
- WhatsApp share message with customer name
- NIGHT GEL normalized to Moisturizer
- Obat Totol normalized to ACNE SPOT

## Required environment variables
Copy `.env.example` to `.env.local` for local development, or add the same variables in Vercel:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_GDRIVE_BRIDGE_URL` (optional until Apps Script web app is deployed)
- `VITE_GDRIVE_ROOT_FOLDER_ID=1uCA7VT14LvFZ69OppUMSjuaSKN6LGoRl`

## Supabase setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in SQL Editor.
3. Run `supabase/seed.sql`.
4. Add the two Supabase environment variables.
5. Build/deploy with Vercel.

## Local development
```bash
npm install
npm run dev
```

## Vercel
Import the Git repository and set the environment variables above. The included `vercel.json` handles SPA routing.

## Google Drive
`google-apps-script/Code.gs` is an optional bridge for consultation card files. It creates/uses folders under the provided root folder and returns file URLs. Deploy it as a Google Apps Script Web App under the Google account that owns/has edit access to the folder.

## Important production security
The browser uses the Supabase anonymous key only. Do not put a Supabase service-role key in Vercel client environment variables. The SQL policies restrict product/user management and cross-BA consultation visibility to SEL/TNDS roles.

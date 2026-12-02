# ChamaFlow — Supabase migration workspace

This is a staged migration of ChamaFlow v2 to Supabase PostgreSQL and Supabase Auth. The current package includes the original v2 UI/business logic, a PostgreSQL schema, initial Auth middleware, and secure chama onboarding RPCs.

## Membership setup selected for this project

ChamaFlow supports both ways of bringing members into a chama:

1. **Email-restricted invitation:** The chairperson creates an invitation tied to a specific email address and shares the generated code with that person. The recipient must register/sign in using that email.
2. **Shareable joining code:** The chairperson creates a code that can be shared with multiple people, with a maximum-use count and expiry date.

In both cases, a user signs in and submits the code. This creates a pending request; it does not grant membership immediately. The chairperson must approve the request. Approved users receive the ordinary `member` role. Only the `create_chama` function assigns the initial `chair` role to the chama creator.

The SQL functions are exposed in `src/lib/onboarding.ts` as typed helpers:

- `signUpWithEmail`
- `signInWithEmail`
- `signOut`
- `getCurrentSession`
- `createChama`
- `createChamaInvitation`
- `requestChamaMembership`
- `reviewChamaJoinRequest`

## Configure the frontend

Create `.env.local` in the project root:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

Only the publishable key may be used in the browser. Never put an `sb_secret_...` or service-role key in a `VITE_` variable.

## Database setup

The current `supabase.sql` contains the schema, RLS policies and onboarding RPC functions. Review it in a development Supabase project before executing it. It is designed for a fresh ChamaFlow schema and is not a general-purpose migration for an existing unrelated database.

In Supabase Dashboard:

1. Open SQL Editor.
2. Review `supabase.sql` and execute it in the intended project.
3. Enable Email in Authentication → Sign In / Providers.
4. Configure the local and production redirect URLs under Authentication → URL Configuration.

## Important migration status

The frontend client configuration and reusable Auth/onboarding functions are prepared, but the existing `src/App.tsx` and Express API still contain the v2 demo/PIN and SQLite paths. The remaining backend conversion is substantial: every existing action must be ported to PostgreSQL transactions, API routes must verify Supabase access tokens, and the UI must be switched to the new Auth and chama-selection flow. Do not treat this package as production-ready or assume that the live Supabase project has been changed.

The user has confirmed there are currently no real chama members, so there is no member or financial history to import. The legacy SQLite demo data is sample data and should not be imported as real users.

## Tests

Run:

```bash
npm install
npm test
npm run build
```

The existing Node regression suite exercises the legacy business logic. It does not prove that Supabase SQL, Auth, RLS or the PostgreSQL API port work. Live Supabase integration tests remain outstanding.

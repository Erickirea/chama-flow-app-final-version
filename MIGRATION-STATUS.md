# ChamaFlow v3 Supabase migration status

This package is a staged migration foundation. It is not yet a complete replacement of the SQLite API.

## Completed in this stage

- Supabase frontend client configured with the Project URL and publishable key.
- Supabase Auth helper functions for email/password registration, login, logout and session retrieval.
- PostgreSQL onboarding RPCs:
  - `create_chama`: creates a chama and atomically assigns its creator the `chair` role.
  - `create_chama_invitation`: generates a random joining code, stores only its SHA-256 hash, supports optional email restriction, usage limits and expiry.
  - `request_chama_membership`: authenticated users submit a join request using an invitation code.
  - `review_chama_join_request`: the chairperson approves or rejects a pending request; approved users are added as ordinary members.
- RLS policies for invitation visibility and join-request visibility.
- The old broad member-management policy was removed so users cannot grant themselves privileged roles through direct table writes.
- No existing member or financial records need importing because the user confirmed the chama currently has no members.

## Still outstanding — do not treat as production complete

- The existing Express routes and `server/actions.js` still use SQLite and local PIN sessions.
- The current `src/App.tsx` still contains the legacy demo name/PIN login and has not yet been switched to Supabase Auth.
- The Express API still needs asynchronous PostgreSQL repository methods and per-request Supabase JWT verification.
- The existing business rules (contributions, penalties, voting, payout selection/overrides, cycle closing, notes and reports) must be ported and regression-tested against PostgreSQL transactions.
- Email delivery for invitations is not wired to an SMTP provider or Edge Function. The database creates a code that a chairperson can share by email or another channel; email sending is a separate integration.
- The SQL has not been executed against the user's live Supabase project. Review and test it in a development project before production.
- Multi-chama selection is not yet wired into the backend. The current legacy auth middleware assumes one active membership and must be replaced.

## Supabase setup

1. In Supabase Dashboard, open SQL Editor and run `supabase.sql` on the intended project. This is designed for the staged schema in this package; do not run it over an unrelated production schema without a backup and review.
2. In Authentication → URL Configuration, add the local frontend URL `http://localhost:5173` and the appropriate redirect URLs for local and deployed environments.
3. Enable Email under Authentication → Sign In / Providers.
4. Configure the frontend `.env.local` using `.env.example`. Only the Project URL and publishable key belong in `VITE_` variables.
5. Keep any `sb_secret_...` key server-side only. Do not paste it into chat, commit it, or put it in a `VITE_` variable. The previously exposed secret should be rotated before production use.

## Membership flow

- A signed-in user creates a chama through `create_chama`; the database assigns the creator as chairperson in the same transaction.
- The chairperson generates an invitation code. It can be restricted to a specific email, limited by number of uses and set to expire.
- Another signed-in user submits the code through `request_chama_membership`.
- The chairperson reviews the pending request through `review_chama_join_request`.
- Only approval creates an active `member` record. The applicant cannot choose their own role.

## Data safety

There are no existing members or member financial records to import, according to the user. Keep the SQLite/demo implementation untouched until the PostgreSQL port is complete. The existing demo data must not be treated as production member data.

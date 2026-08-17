# Frontend → Supabase migration notes

## Done
- `src/lib/api.js` — new Supabase client, AI calls via edge function, all data access
- `src/lib/assist.js` — feature helpers now call `aiCall()`; **all prompts moved server-side**
- `src/context/AuthContext.jsx` — real Supabase auth, exposes `user` and `org`
- `src/pages/Login|Signup.jsx` — async, with email-confirmation state
- `src/components/ProtectedRoute.jsx` — waits for auth to resolve before redirecting
- `src/pages/EmailAssistant|Reminders|Vault.jsx` — fully on Supabase
- `src/pages/Settings.jsx` — **API-key field removed**, usage meter added

## NOT migrated yet (still on localStorage)
- `src/pages/Dashboard.jsx` — workspaces
- `src/pages/Workspace.jsx` — chat

These are the older pre-existing pages. They still import `src/lib/storage.js`
and will keep working locally, but their data is browser-only and won't sync.

Migrating them needs the `chat_sessions` / `chat_messages` tables (already in
the schema) plus the shared-chat routing from `TEAM_FEATURES_SPEC.md` — the
private-exchange flow has to be designed in before chat goes multi-user, not
bolted on after.

## Setup
1. `npm install`
2. Copy `.env.example` → `.env.local`, fill in Supabase URL + anon key
3. `npm run dev`

## Before deploying
- Set `ALLOWED_ORIGIN` secret to the real domain (not `*`)
- Add the Netlify URL to Supabase → Authentication → URL Configuration
- Netlify env vars: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`

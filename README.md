# Kvizolov — MVP frontend

Static Cloudflare Pages frontend connected to the existing Supabase project.

## Included
- Email/password registration and login through Supabase Auth.
- Profile username saved to `public.profiles`.
- One daily attempt per account enforced by the database unique constraint and RPCs.
- 7-second server-validated answers through `start_daily_quiz`, `resume_daily_quiz`, and `submit_quiz_answer`.
- Per-browser answer-option shuffling while submitting original option indexes to the server.
- Monthly leaderboard through `get_monthly_leaderboard`.
- Server-backed personal monthly points and streak display.

## Deploy to Cloudflare Pages
1. Upload this folder to a Git repository, or use Cloudflare Pages direct upload.
2. Set the Pages build command to empty (static site) and the output directory to `/` (repository root).
3. Keep `index.html` and `_headers` in the deployed root.
4. In Supabase Auth settings, set the Site URL to the final public domain and add the domain plus local development URL to Redirect URLs.
5. Test sign-up, email confirmation, sign-in, username setup, one complete quiz, a second start attempt, resume after refresh, and the monthly leaderboard.

## Important launch gates
- The current daily game in Supabase is intentionally unpublished. Publish only after the question set and rules are approved.
- Real prizes are not active. Publish official terms, sponsor details, eligibility and winner verification before advertising prizes.
- Friend challenges and an admin question-management screen are not implemented yet.
- The publishable key is intentionally used in the browser. Never put a Supabase secret/service-role key in this frontend.
- This frontend depends on the existing database RPCs and RLS policies; it is not a replacement for server-side enforcement.

## Admin access
- `admin.html` is the question and daily-round management screen.
- The first owner account must be registered through the main site. Then its Auth user ID must be added to the private `private.admin_users` table by the project owner. The admin role is not stored in user-editable metadata.
- The public admin RPCs are invoker wrappers. Privileged implementations live in the non-exposed `private` schema and independently verify membership in `private.admin_users`.

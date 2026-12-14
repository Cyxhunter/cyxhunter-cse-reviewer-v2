# Cyxhunter CSE Reviewer – Expanded Edition

## Included
- 1,047 original practice questions (47 initial items + 1,000 added items).
- Professional and Subprofessional question filtering.
- Lessons, randomized practice, daily challenge, and timed full-length simulations.
- Subject-specific accuracy analytics and recent session history.
- Local browser persistence plus optional Supabase email authentication and cross-device progress sync.
- No paid AI API required.

## Deploy on Render
1. Push `index.html`, `README.md`, and `supabase-schema.sql` to GitHub.
2. In Render choose **New + → Static Site**, connect the repository, leave Build Command blank, set Publish Directory to `.` and deploy.

## Configure Supabase cloud sync
1. Create a Supabase project.
2. In **Authentication → Providers**, enable Email. Configure email confirmation to suit your deployment.
3. Open **SQL Editor** and run the complete contents of `supabase-schema.sql`. This creates `public.user_progress` with row-level security so each signed-in user can access only their own row.
4. In **Project Settings → API**, copy the Project URL and the public anon/publishable key. Never use or expose the `service_role` key in a browser.
5. Open the deployed app, enter the Project URL and public key in the Cloud Progress Sync panel, then create an account or sign in.
6. Sign in on another device with the same account to retrieve saved progress.

## Data and security notes
- Passwords are handled by Supabase Auth; this app does not store passwords.
- The public anon/publishable key is designed for browser use when RLS is correctly configured.
- Progress data is stored as one JSON document per authenticated user. RLS restricts read/write access to `auth.uid() = user_id`.
- Local progress continues to work if Supabase is not configured or is temporarily unavailable.
- If email confirmation is enabled, users must confirm their email before signing in.
- The app stores the Supabase URL and public key in the browser's localStorage for convenience.

## Question bank note
Questions are independently authored practice items, not actual, leaked, or endorsed CSC examination questions. Some subject families use varied numerical values and scenarios to provide broad practice; review explanations and consult official references for legal/current details. Verify current CSC coverage and examination instructions at https://csc.gov.ph/.

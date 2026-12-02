# Pickleball League Manager — launch guide

This is a deployable web app intended to work on phones, tablets and computers. It uses **Supabase** for permanent shared data and passwordless email sign-in, and **Vercel** for hosting.

## What is included
- Shared cloud database for players, weekly game scores, league settings and playoff matches.
- Public read-only standings/history; authorized administrators can enter and delete scores, manage players, change settings and record playoff results.
- Individual statistics: games played, wins, losses and win percentage.
- Configurable minimum games to qualify (default 5).
- Top-eight qualification and seeded quarterfinals, semifinals and final.
- CSV downloads for standings and match history.
- Player deactivation retains their historical match records.

## 1. Create the database
1. Create a free project at https://supabase.com.
2. In the project, open **SQL Editor**.
3. Open `supabase/schema.sql` from this project, copy its entire contents into the SQL Editor and run it.
4. In **Project Settings → API**, copy the Project URL and the publishable/anon key. The app uses only the public anon/publishable key; never put a Supabase `service_role` key in the browser app.

## 2. Configure email sign-in
1. In Supabase, open **Authentication → URL Configuration**.
2. Add your eventual Vercel website URL to the allowed redirect URLs after deployment (for example `https://your-league.vercel.app/**`).
3. For local testing, also allow `http://localhost:3000/**`.
4. Supabase email OTP/magic-link authentication is enabled by default. Configure SMTP in Supabase if you want reliable delivery to a larger group.

## 3. Make yourself an administrator
1. Run the app locally or deploy it.
2. Enter your email on the sign-in panel and click the emailed link.
3. In Supabase, open **Authentication → Users**, find your account and copy its User UID.
4. In SQL Editor, run:
   `insert into public.league_admins(user_id) values ('PASTE-YOUR-USER-UID');`
5. Refresh the app. Your account should now show **Administrator**.
6. To add another admin, have them sign in once, then add their User UID to `league_admins` in the same way.

Everyone can view the public scoreboard. Only users listed in `league_admins` can make changes.

## 4. Deploy online with Vercel
1. Create a GitHub account if you do not have one.
2. Create a new GitHub repository and upload the contents of this project folder.
3. Create an account at https://vercel.com and choose **Add New → Project**.
4. Import your GitHub repository. Vercel detects Next.js automatically.
5. In Vercel project **Settings → Environment Variables**, add:
   - `NEXT_PUBLIC_SUPABASE_URL` = your Supabase Project URL
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = your Supabase publishable/anon key
6. Deploy. Vercel will provide a public URL such as `https://your-league.vercel.app`.
7. Add that URL to Supabase Authentication's allowed redirect URLs, then redeploy if needed.

## 5. Test before using it for league night
- Add at least four players.
- Enter a game with four distinct players and a non-tied score.
- Confirm each of the four players gets one game played and the winning pair each gets one win.
- Enter a second game with different partners and check that standings recalculate.
- Change the minimum games threshold and confirm qualification changes.
- Test CSV downloads.
- Once eight players meet the minimum, generate the playoff bracket and record test results.

## 6. Open it like an app on phones
After deployment, open the Vercel URL in Safari (iPhone) or Chrome (Android).
- iPhone: tap **Share → Add to Home Screen**.
- Android: open browser menu → **Add to Home screen** or **Install app** (wording varies).

This creates an icon that opens the league website in an app-like full-screen window. It is not currently distributed through the Apple App Store or Google Play.

## Important notes / current limitations
- Hosting and database accounts are separate services; free tiers may have limits and provider terms can change.
- The league is a single shared league/season database. For a new season, export the old season first and use a fresh Supabase project/database or extend the schema with season IDs.
- The playoff bracket is for an individual seeded tournament. The app records playoff scores and advances winners. Review the bracket carefully before relying on it for a live event.
- The app does not yet provide automatic player self-registration, invitations, push notifications or automatic weekly scheduling.
- Use a backup/export routinely. CSV exports are provided for regular-season standings and game history.

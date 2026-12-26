# Operation Better Every Day

A free, installable PWA starter for iPhone and desktop.

## Included
- Daily habit checkboxes and progress
- Weekly meal plan
- Four workout plans
- Grocery checklist
- Weekly energy/hunger check-in
- Offline app shell and local progress
- Optional Supabase cloud sync (same account on iPhone and computer)

## Publish free with GitHub Pages
1. Create a free GitHub account and a new **public** repository named `operation-better-every-day`.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
3. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish your site. Open its URL on your iPhone in Safari.
5. Tap Share → Add to Home Screen → Add.

## Enable free cross-device sync (Supabase)
1. Create a free project at https://supabase.com/.
2. In the Supabase SQL Editor, run the contents of `supabase-setup.sql`.
3. In Project Settings → API, copy the Project URL and the **anon/public** key.
4. In `index.html`, replace the empty values in `CONFIG`:
   `supabaseUrl:"YOUR_PROJECT_URL",supabaseAnonKey:"YOUR_ANON_PUBLIC_KEY"`
5. Commit the updated `index.html` to GitHub.
6. In Supabase Authentication → URL Configuration, add your GitHub Pages URL as the Site URL and an allowed Redirect URL.
7. Open the app, go to Check-in → Account & sync, enter your email and request a sign-in link. Use the same email on your computer.

The anon/public key is intended for browser use; never put a Supabase service-role key in this app. Row Level Security in the supplied SQL ensures users can only access their own row.

## Notes
- Until Supabase is configured, checklists are saved in that browser/device only.
- This starter has no calorie logging and does not send data to a third party until you configure Supabase.
- Meal/workout plans are editable in the JavaScript arrays near the top of the script.

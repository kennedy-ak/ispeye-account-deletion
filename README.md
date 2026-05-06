# iSpeye Account Deletion Page

Static page satisfying Google Play / App Store account deletion requirements.

## Setup (5 min)

### 1. Create Formspree form
1. Sign up free at https://formspree.io (50 submissions/month free)
2. Create new form → name it "iSpeye Account Deletion"
3. Copy your form endpoint, looks like: `https://formspree.io/f/abcd1234`

### 2. Wire it up
Open `index.html`, replace `YOUR_FORM_ID` in the `<form action="...">` line with your form ID:

```html
<form id="deletionForm" action="https://formspree.io/f/abcd1234" method="POST">
```

Replace `belmontsolutionsgh@gmail.com` with your real support email (two places).

### 3. Deploy

**Vercel (fastest):**
```
npm i -g vercel
cd account-deletion-page
vercel --prod
```

**Netlify drop:** drag this folder onto https://app.netlify.com/drop

**GitHub Pages:** push to a repo, Settings → Pages → enable.

You get a public URL like `https://ispeye-delete.vercel.app`.

### 4. Submit URL to Play Store
Play Console → App content → Data safety → Account deletion → paste your URL.

## How it works
- User fills form (email + reason + confirm checkbox)
- Submission goes to Formspree → emails you instantly
- You delete the account manually in Supabase within 30 days
- Reply to user from Formspree dashboard confirming deletion

## Manual deletion checklist (per request)
1. Verify email matches a real account (Supabase dashboard → Authentication → Users)
2. Delete user's storage: scan images in `eye-scans` bucket under their UID
3. Delete rows in `scan_history` (or whatever table) where `user_id = <uid>`
4. Delete the auth user
5. Reply confirming completion

## Anti-spam
- `_gotcha` honeypot field (Formspree auto-blocks bots)
- Formspree includes built-in spam filter
- Add reCAPTCHA in Formspree settings if abuse appears

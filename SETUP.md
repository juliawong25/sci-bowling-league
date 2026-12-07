# SCI's Bowling League: setup (about 15 minutes)

Same setup as the SCI recs page: GitHub Pages hosts the page, and your existing Firebase project stores the data. No logins: teammates pick their name once on each device.

## Files

- `index.html`: the whole app
- `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: the home-screen app name and icon

## 1. Copy your Firebase config

1. On GitHub, open your `sci-rei-exchange` repo, then `index.html`, and find the `firebaseConfig = { ... }` block.
2. Copy the six values (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId).
3. In the new `index.html`, find **STEP 1 OF SETUP** near the bottom and paste them between the quotes in `FIREBASE_CONFIG`. You can also do this after uploading, in step 4.

The league saves only to collections that start with `bowling_`, so it never touches your recs data.

## 2. Check the Firestore rules

Firebase console → `sci-rec-exchange` → Firestore Database → **Rules**.

- If the rules contain `match /{document=**} { allow read, write: if true; }`, nothing to do.
- Otherwise, add this inside `match /databases/{database}/documents { ... }`, then **Publish**:

```
match /{coll}/{doc=**} {
  allow read, write: if coll.matches('bowling_.*');
}
```

- If you see `request.time < timestamp.date(...)`, that is a test-mode expiry date. Both apps stop working on that date unless you change it.

## 3. Create the repo and upload

1. GitHub → **New repository** → name `sci-bowling-league` → **Public** → Create.
2. Click **uploading an existing file**, drag in all five files, and **Commit changes**.

## 4. Turn on GitHub Pages

1. Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch **main**, folder **/ (root)** → Save.
2. After 1–2 minutes the app is live at **https://juliawong25.github.io/sci-bowling-league/**
3. If you haven't pasted the config yet: open `index.html` in the repo → pencil icon → paste it at STEP 1 → Commit.

## 5. Test, then share

1. Open the link on your computer → **Join the league** → add your name and photo → plan a goal.
2. On your phone, open the link in Safari → tap your name (no need to join again) → Share → **Add to Home Screen**.
3. Send the link to the team. Each person joins once, then taps their name on any other device.

## Good to know

- **Anyone with the link can see and edit the board**, just like the recs app. Use first names, and keep goals free of anything private.
- **Updating later:** edit `index.html` in the GitHub web editor and commit. Changes go live in a minute or two. In Safari, refresh to see them.
- **Free Firebase limits** (50,000 reads a day) are far more than a team this size will use.
- **"Not you? Switch bowler"** is under Edit profile, for a shared or borrowed device.

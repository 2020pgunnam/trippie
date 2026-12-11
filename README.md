# Trippie

A personal trip and flight tracker: a spinnable globe of every route you've flown, trips with
plans attached (stays, food, activities), flight stats, and a yearly passport.
Sign in with Google; each person's data is private to their account.

- **Live site:** https://trippie.web.app (also https://trippie-62d14.web.app)
- **Stack:** one static page (`public/index.html`) + Firebase Auth (Google) + Cloud Firestore.
- **Data model:** `users/{uid}/trips|flights|plans|airports/{id}`. Rules in `firestore.rules`
  allow a signed-in user to read and write only their own documents.

## Deploy

Pushing to `main` deploys hosting and Firestore rules through GitHub Actions
(`.github/workflows/deploy.yml`). It needs one repository secret:

- `FIREBASE_SERVICE_ACCOUNT` — the full JSON of a service account key for `trippie-62d14`
  (Firebase console → Project settings → Service accounts → Generate new private key).

Manual deploy from your machine:

```sh
npm i -g firebase-tools
firebase login
firebase deploy --only hosting,firestore:rules
```

## Importing data

Sign in, open the profile menu (your photo, top of the panel) → **Import data from a file**, and
pick a Trippie backup JSON. **Download a backup** saves everything you have as JSON.
Backups are personal data — keep them out of this repo (`data/` is git-ignored).

# KeepSafe

KeepSafe is a password manager for Android, made by [Lumera](https://lumerahub.pt). It is on [Google Play](https://play.google.com/store/apps/details?id=com.orbytek.keepsafe) in six languages: Portuguese (Portugal and Brazil), English, Spanish, French and German.

This repository holds screenshots and notes about the design. The app and API source are private.

## What it does

- Stores logins and notes in an encrypted vault, with categories, favourites and search.
- Fills logins in other apps through Android Autofill, after a fingerprint, face or PIN check, and offers to save new logins.
- Checks saved passwords against known data breaches and warns about weak, reused and old passwords. A security level and medals on the Security tab show what to fix next.
- Generates strong passwords and imports from Chrome, Firefox, Bitwarden, LastPass or 1Password through a CSV file.
- Makes encrypted backups and works offline.

## Security

- Each vault item is encrypted on the phone with AES-GCM before it is synced. The keys come from the master password through Argon2id.
- The app derives two separate keys from the password: one to sign in and one to unwrap the vault. The server only ever sees the first.
- A Recovery Code restores access to the vault if the master password is lost.
- The breach check uses the Have I Been Pwned range API: the phone sends the first 5 characters of a SHA-1 hash and compares the results locally.
- Screenshots are blocked inside the app, the clipboard clears itself after copying, and the vault locks after a set time.

## Architecture

| Part | Technology |
|---|---|
| App | Flutter (Android; a Windows build is in progress) |
| API | Cloudflare Workers, TypeScript |
| Database | PostgreSQL on Neon |
| Notifications and media | Firebase Cloud Messaging, Cloudflare R2 |
| Revenue | AdMob (full-screen and rewarded ads), Google Play Billing (one-time Lifetime purchase) |

More detail is in [architecture/overview.md](architecture/overview.md) and [docs/](docs/).

## Screenshots

The screenshots below are from an earlier version, before the Lumera redesign. Current images are on the [Google Play listing](https://play.google.com/store/apps/details?id=com.orbytek.keepsafe).

<p align="center">
  <img src="screenshots/02_home.jpeg" width="220"/>
  <img src="screenshots/04_profile.jpeg" width="220"/>
  <img src="screenshots/07_about.jpeg" width="220"/>
</p>

## Author

Diony Costa · [LinkedIn](https://www.linkedin.com/in/diony-silva-costa-77b9a3225) · dev.diony.costa@gmail.com

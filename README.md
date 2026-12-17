# Gains Club — Android app

A workout tracker for the Gains Club hypertrophy phase (weeks 1–5): both four-session programmes, rep-range rotation, per-set logging, rest timer, session clock and a body weight log. It's a single web page packaged with [Capacitor](https://capacitorjs.com), so it runs fully offline and keeps everything on the phone.

## Install on the phone
1. Open the repo's **Releases → gains-latest** on the phone and download `Gains-Club.apk`.
2. Open it, allow "install unknown apps" for the browser if asked, then install.
3. To update, install the newer APK over the top. Saved logs are kept.

Every push builds a fresh APK (GitHub Actions → *Build Android APK*).

## Backups
Logs live on the phone. Use **Export backup** (bottom of the app) now and then, and **Import backup** on a new phone.

## Layout
- `www/index.html` — the whole app (edit this)
- `www/vendor/` — Capacitor runtime and fonts, copied from `node_modules` by `npm run vendor`
- `android/` — Capacitor Android project
- `assets/` — icon / splash source images (`npx capacitor-assets generate --android`)

## Building locally
Needs Node 24+, JDK 21 and the Android SDK:
```
npm ci
npm run sync
cd android && ./gradlew assembleRelease
```

## Signing
If the `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASSWORD` and `ANDROID_KEY_ALIAS` repo secrets are set, CI signs with that key. Otherwise it uses the committed `android/app/debug.keystore` (password `android`, not a secret). Changing key means uninstalling the old app first, so export a backup before you do.

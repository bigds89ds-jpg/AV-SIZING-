# AV Room Sizing — Android app

An Android app for AV site surveys: display sizing, kit suggestions, elevation and room plan drawings, and a PDF summary. It is the AV Room Sizing page packaged with [Capacitor](https://capacitorjs.com), so it runs fully offline and keeps projects on the phone.

## Install on the phone
1. Open the repo's **Releases → latest** on the phone and download `AV-Room-Sizing.apk`.
2. Open it, allow "install unknown apps" for the browser if asked, then install.
3. To update, install the newer APK over the top. Saved projects are kept.

Every push builds a fresh APK (GitHub Actions → *Build Android APK*).

## Moving projects across from the browser version
In the old page tap **Export backup**, then in the app tap **Import backup** and pick that file.

## Layout
- `www/index.html` — the whole app (edit this)
- `www/vendor/` — jsPDF, copied from `node_modules` by `npm run vendor`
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

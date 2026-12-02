# Kanji Writer

Writing practice for 668 JLPT kanji (N5–N3), from your encyclopedia PDF. You see the meaning, write the kanji, check it, and grade yourself. Hana, a flower buddy, grows as you master kanji and wilts if you skip days. A timer logs your study time, and a Stats screen shows progress, the last 7 days, weak themes and weak kanji.

## Get the APK (no Android Studio needed)
1. Create a new GitHub repository and push this folder to the `main` branch.
2. Open the repo's **Actions** tab → **Build Android APK** (it also runs on every push; or use *Run workflow*).
3. When it finishes, open the run and download **kanji-writer-apk** → unzip → `app-debug.apk`.
4. Copy it to your phone and install (allow "install unknown apps" when asked).

## Run locally instead
Needs Node 20, Java 17 and Android Studio/SDK: `npm install && npx cap add android && npx cap sync android && npx cap open android`

## Edit the app
All UI and data live in `www/index.html`. Progress is stored on the device (localStorage).

## Backup
Stats → Backup: **Export file** opens the share sheet (save to Drive/Files), **Import file** restores a `.json` backup (replaces current progress). **Copy / Paste** is a fallback that uses plain text.

## App icon
`assets/icon-only.png`, `icon-foreground.png` and `icon-background.png` are turned into all Android icon sizes during the build (`capacitor-assets`). Replace those three 1024×1024 PNGs to change the icon.

## Signing (installing updates over an old APK)
`debug.keystore` is a fixed debug key committed to the repo. The workflow copies it to `~/.android/` before building, so every build has the same signature and a new APK installs over the old one. (If you previously installed an APK from a build with a *different* key, uninstall it once first; progress is stored on the device, so use Stats → Backup → Export before uninstalling.) Don't reuse this key for a Play Store release.

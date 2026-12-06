# Critical Loot — Android-ready PWA source

This is a working, mobile-first web app prototype designed for the Samsung Galaxy S24. It includes local save persistence, quest tracking, XP/levels, gold, creature bestiary (50 roster entries), duplicate-to-essence rewards, D20 rolling animation and reward tiers, inventory, guild hall naming, achievements, and save export/import.

## Run locally
Serve the `www` directory from a local HTTP server. Service workers and PWA installation require HTTPS or localhost.

## Install on a Galaxy S24
1. Host the contents of `www` on an HTTPS website (GitHub Pages, Netlify, or another static host).
2. Open the HTTPS address in Samsung Internet or Chrome on the S24.
3. Choose **Install app** or **Add to Home screen** from the browser menu.

## APK status
This source package is not a signed Android APK. Building a native APK requires the Android SDK/Gradle build environment and signing configuration, which are not present in this workspace. The PWA can be installed on the phone without an APK once hosted over HTTPS. A Capacitor/Android wrapper can be added and built in Android Studio to produce a distributable APK.

## Important limitations of this first functional build
- Save data is local to this browser/device; no account or cloud sync yet.
- Chest art currently uses emoji/CSS and a remote atmospheric background image; the custom cinematic assets need to be integrated as optimized local assets in a later art pass.
- Evolution UI, equipment stats, sound/music, weather/day-night effects, and full weekly reset scheduling are not implemented yet.
- Weekly guaranteed chest is not yet a live scheduled system; D20 chests are playable and save rewards.

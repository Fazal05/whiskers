# Whisker Grid: Android build guide

This folder is a complete Capacitor project. The game lives in `www/index.html`.
The native Android project is in `android/`. I could not compile it in my environment
(no Android SDK), so the first build happens on your machine.

## One-time setup
1. Install Node.js (LTS) and Android Studio (it includes the Android SDK and JDK).
2. In this folder run:  `npm install`
3. Run:  `npx cap sync android`
4. Run:  `npx cap open android`  (opens Android Studio). Wait for Gradle sync to finish.

## Test on your phone
- Turn on Developer options and USB debugging on your Android phone, plug it in,
  then press the green Run button in Android Studio.
- Or use an emulator: Tools > Device Manager > Create device.

## Before you publish (important)
1. **Change the app ID** `com.whiskergrid.game` to your own (for example `com.yourname.whiskergrid`).
   Edit `appId` in `capacitor.config.ts`, `applicationId` and `namespace` in `android/app/build.gradle`,
   and the package folders under `android/app/src/main/java/`. It cannot be changed after release.
2. Build a signed bundle: Build > Generate Signed Bundle / APK > Android App Bundle (.aab).
   **Back up your keystore file and passwords.** If you lose them you cannot update the app.
3. Create a Google Play Console account (one-time registration fee), create the app, and upload the .aab.
4. Store listing needs: the 512x512 icon (`play-store-icon-512.png`), a 1024x500 feature graphic,
   at least 2 phone screenshots, a short and full description, and a privacy policy URL.
5. Fill in the Data safety form and content rating. Ads, analytics and a cat theme that may attract children
   mean you must pick the target age group carefully (Families policy rules apply if kids are a target).

## Updating the game
Edit `www/index.html`, then run `npx cap sync android` and rebuild. Raise `versionCode` in
`android/app/build.gradle` for every upload.

## Adding real ads (replaces the placeholder ad break)
1. `npm install @capacitor-community/admob` then `npx cap sync android`.
2. Create an AdMob account and app, and add your AdMob App ID to `AndroidManifest.xml` as the plugin docs say.
3. In `www/index.html`, replace the body of `adGate()` with an AdMob interstitial call
   (keep the pacing: none before level 11, 120 second gap, max 6 per session).
4. Use Google's test ad unit IDs during development. Never click your own live ads.
5. Add a Remove Ads purchase with Google Play Billing (for example the RevenueCat Capacitor plugin).

## Known things to check on a real device
- Fonts: the game requests the Fredoka font online and falls back to the system font offline.
- Share button: Android WebView may not support the share sheet, in which case it copies to the clipboard.
- Progress is saved inside the app's WebView storage. Uninstalling the app clears it.

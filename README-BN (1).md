# Project Bazar — Android build project

This package contains the web app and a Capacitor Android wrapper configuration. It is **not a compiled APK yet**.

## Build an APK
You need a computer with Node.js (LTS), Android Studio, and the Android SDK.

1. Extract this ZIP.
2. Open a terminal in the extracted `project_bazar_android` folder.
3. Run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
4. In Android Studio, wait for Gradle sync to finish.
5. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. Android Studio will show the generated APK location. For a shareable release APK, use **Build → Generate Signed Bundle / APK** and create a signing key.

## Important demo limitations
- The app currently uses browser/device local storage. Listings and saved items are stored on that device only.
- The sample projects are demo content.
- Real accounts, server database, payments, seller verification, and secure project-file delivery are not connected.
- The optional project image field currently changes the card icon only; image upload/storage is not implemented.
- Do not accept payments until a trusted backend and payment provider are integrated.

## Included files
- `www/index.html` — app layout
- `www/style.css` — responsive design
- `www/app.js` — supplied app logic
- `www/manifest.webmanifest` and `www/sw.js` — install/offline support
- `capacitor.config.json` — Android wrapper configuration

## Build APK automatically with GitHub Actions (no Android Studio on your phone)
1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Select **Build Project Bazar APK** and tap **Run workflow**.
4. When the workflow finishes successfully, open its run page and download the artifact named **Project-Bazar-debug-APK**.
5. Extract the downloaded artifact ZIP to get `app-debug.apk`, then install it on your Android phone. Android may ask you to allow installs from that source.

This produces a debug APK for testing. A Play Store release needs a signed release build and a securely stored signing key.

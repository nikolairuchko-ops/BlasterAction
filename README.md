# BLASTER — Android project

Android WebView wrapper for BLASTER 3D. Project targets Android 6.0+ (API 23), launches in landscape immersive mode.

## Build APK
The GitHub Actions workflow is in `.github/workflows/build-apk.yml`. Push to `main` or run **Actions → Build BLASTER APK** manually. Download the `BLASTER-debug-apk` artifact from the workflow run.

## Project layout
- `app/src/main/java/com/nikstudio/blaster/MainActivity.java` — Android WebView activity
- `app/src/main/assets/index.html` — game entry point
- `app/src/main/AndroidManifest.xml` — app configuration
- `.github/workflows/build-apk.yml` — CI build

The game uses Three.js from jsDelivr, so internet access is required on first launch. This is a debug build, not a Play Store release.

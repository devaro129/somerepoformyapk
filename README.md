# AnimeSalt Browser

A lightweight Android WebView app that opens https://animesalttv.to/ on launch.

## Build an APK

The GitHub Actions workflow builds a debug APK on every push to `main`, and can also be started manually from **Actions → Build Android APK → Run workflow**.

When the run succeeds, open its summary and download the **AnimeSalt-Browser-debug-apk** artifact. Install `app-debug.apk` on your Android phone. If Android blocks the install, allow your browser or file manager to install unknown apps.

## Compatibility

- Android 7.0 (API 24) or newer
- Uses the Android system WebView; keep Android System WebView / Chrome updated.
- Internet connection required.

This is an independent WebView wrapper, not an official app for the website. Website availability, playback, ads, and login behavior remain controlled by the website.

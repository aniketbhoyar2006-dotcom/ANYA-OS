ANYA-OS 1.0 Android project

Your supplied index.html is wrapped in a simple Android WebView app.

BUILD APK WITHOUT INSTALLING ANDROID STUDIO (GitHub Actions):
1. Create/sign in to a GitHub account.
2. Create a NEW repository and upload the CONTENTS of this folder.
3. Open the repository's Actions tab.
4. Select "Build ANYA-OS APK" and press "Run workflow" (or wait for the first push build).
5. Open the completed workflow run, find Artifacts, and download ANYA-OS-1.0-debug-apk.
6. Extract the downloaded artifact ZIP; app-debug.apk is inside. Transfer it to your Android phone and install it.

LOCAL BUILD:
Open this folder in Android Studio, let Gradle sync, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).

NOTES:
- This is a debug APK, not a Play Store release-signed APK.
- The supplied HTML is an offline prototype; it does not connect to a live AI service.
- The HTML references a web manifest and service worker that were not supplied. The Android wrapper loads index.html directly.
- Voice recognition support depends on the Android WebView/device and may not work in this local-file wrapper.

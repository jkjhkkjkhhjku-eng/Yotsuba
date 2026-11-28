# Yotsuba for Android

This Android wrapper packages the current Yotsuba web app locally. It loads the bundled app through AndroidX `WebViewAssetLoader`, so the interface and tracker data work offline. The optional PC AI connection needs internet access.

## Build

Install JDK 17 or newer and Android SDK Platform 36 with Build Tools 36.0.0, then run:

```powershell
.\gradlew.bat assembleDebug
```

The build copies `index.html`, `sw.js`, the manifest, icons, and background video from the repository root into the app package. The installable debug APK is written to `app\build\outputs\apk\debug\app-debug.apk`.

## Install on a phone

Copy the APK to the phone, open it from the Downloads or Files app, and allow that app to install unknown apps if Android asks. Yotsuba's **Download backup** and **Restore from backup** actions use Android's system file picker.

Tracker data is stored in the app's private browser storage. It does not sync automatically with the website or other devices; use a JSON backup to transfer it.

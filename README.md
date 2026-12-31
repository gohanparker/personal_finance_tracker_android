# Personal Finance Tracker for Android

Native Kotlin and Jetpack Compose companion app for [Personal Finance Tracker](https://github.com/gohanparker/personal_finance_tracker). The app stores a local Room database on the phone, works offline, and syncs with a running desktop tracker over its local JSON API.

## Build

Requirements: JDK 17 or newer and Android SDK platform 35 with build tools 35.0.0. Set `ANDROID_HOME` or create `local.properties` with your local `sdk.dir` (that file is ignored by Git).

From this repository root:

```bash
./gradlew testDebugUnitTest assembleDebug
```

On Windows PowerShell:

```powershell
.\gradlew.bat testDebugUnitTest assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Connect to the desktop

Start the desktop tracker and its phone API, then connect the phone on the same Wi-Fi network or enter the desktop address manually. The Android app uses the desktop API on port `8502` for account login, transaction sync, and statement uploads. See the desktop repository's `MOBILE_APP.md` for account setup, networking, sync behavior, and troubleshooting.

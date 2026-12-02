# Tuition Fee Manager (Android Studio project)

A private, offline-first tuition fee tracker. The app seeds the 22 students and month entries supplied by the user. Every supplied month starts as Pending; marking a month Paid records the device date. Data is stored locally in the app's WebView local storage.

## Build APK
1. Open this folder in Android Studio (Giraffe or newer; Android Gradle Plugin 8.7.3).
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

No cloud account or internet permission is required by the app. Keep a separate record of important payments; clearing app data or uninstalling the app can erase local records.

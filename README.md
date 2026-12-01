# ZomdroidHeadlessConfigurator

Built with **APK Forge — Gemini Web-to-APK Builder**.

- **Package ID:** `com.apkforge.zomdroidheadlessconfigurator`
- **Version:** `1.0.0` (code `1`)
- **Target SDK:** Android 16 (API 36) / Min SDK 24

## Building Locally
1. Open this folder in Android Studio, or run `gradle assembleDebug` with JDK 17 & Gradle 8.11.1.
2. Your web app lives at `app/src/main/assets/index.html`.

## Cloud Build (GitHub Actions)
Push this repository to GitHub and the included `.github/workflows/build-apk.yml` workflow will automatically compile, sign, and publish `zomdroidheadlessconfigurator-v1.0.0.apk` under **Releases**.

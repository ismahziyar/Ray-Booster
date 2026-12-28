Ray Booster — Android source project
====================================

Status: expanded source project. An installable APK has not yet been built or tested.

Build requirements:
- Android Studio
- Android SDK Platform 35
- Android Gradle Plugin 8.7.3 / compatible Gradle 8.9+
- JDK 17+
Open this folder in Android Studio, sync Gradle, then Build > Build APK(s).

Implemented:
- Battery level, temperature, voltage, charging state, health label and current (where Android exposes them).
- Battery cycle count on Android 14+ when supplied by the device.
- Android thermal status (Android 10+).
- Best-effort thermal-zone temperatures from vendor sysfs.
- Display refresh rate and resolution.
- Available/free RAM.
- Best-effort CPU frequency and system-wide CPU utilization sampling.
- Best-effort GPU frequency; often blocked by vendor kernel permissions.
- 60/90/120 FPS target profiles (labels only; do not force PUBG FPS).
- Exportable diagnostic report using Android document picker.
- Live refresh every 2 seconds with pause/resume.

Limits:
- No root or special permissions requested.
- Does not overclock/undervolt, change thermal limits, spoof iPad view, modify PUBG, or bypass game restrictions.
- Public Android APIs do not guarantee access to all SoC temperatures, GPU clocks, in-game FPS, PUBG graphics preset or exact thermal-throttling causes.
- CPU usage is system-wide, not PUBG-only. Battery health/cycle count may be unavailable on the vendor build.
- Missing data is shown as unavailable, never fabricated.

Application ID: com.raybooster.app
Version: 1.0.0
minSdk: 26 / targetSdk: 35

Optional cloud build:
- Upload this project to a GitHub repository.
- Open Actions and run "Build Ray Booster APK" (or push to main/master).
- Download the generated Ray-Booster-debug-apk artifact from the workflow run.
- The artifact is a debug APK; it is not a Play Store release/signed production build.

برای ساخت بدون GitHub، فایل BUILD_GUIDE_FA.txt را دنبال کنید. خروجی فعلی APK نیست.

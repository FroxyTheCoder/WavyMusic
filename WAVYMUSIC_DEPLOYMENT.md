# WavyMusic — Build & Deployment Guide

This is an Android Studio / Gradle project. The app label is now **WavyMusic**. The original package/application ID (`echo.music.iad1tya`) is intentionally unchanged so existing integrations and upgrade identity are not silently broken.

## Easiest way: Android Studio

1. Install the latest stable Android Studio.
2. Install JDK 21 (Android Studio's bundled JDK is usually suitable; set Gradle JDK to 21 in Settings).
3. Extract this ZIP and open the `Musico-main` folder (the folder containing `settings.gradle.kts`) in Android Studio.
4. Let Gradle Sync finish. Install the Android SDK / Build Tools requested by the project if prompted.
5. For a local debug APK, open **View → Tool Windows → Terminal** and run:
   - macOS/Linux: `./gradlew assembleUniversalGmsDebug`
   - Windows: `gradlew.bat assembleUniversalGmsDebug`
6. The APK should be under `app/build/outputs/apk/` (look for the `universalGms/debug` variant). Install it on a test Android device first.

## Command-line setup

- Install Git, Android Studio/Android SDK, and JDK 21.
- Let Android Studio create `local.properties`, or set `sdk.dir` to your local Android SDK path. Do not commit this machine-specific file.
- From the project root run `./gradlew tasks` (Windows: `gradlew.bat tasks`) to see available tasks.
- Debug build: `./gradlew assembleUniversalGmsDebug`
- Optional tests: `./gradlew test`
- Clean rebuild if needed: `./gradlew clean assembleUniversalGmsDebug`

## Release APK

1. Create a signing keystore and keep it private/backed up.
2. Configure release signing only through local environment variables or a private, untracked Gradle properties file. Never put passwords or keystore files in Git or this ZIP.
3. Confirm the correct build variant and signing config in `app/build.gradle.kts`.
4. Run `./gradlew assembleUniversalGmsRelease` (Windows: `gradlew.bat assembleUniversalGmsRelease`).
5. Test the signed APK on real devices before distributing it. Keep the signing key for every future update.

## Firebase / Google services

`app/google-services.json` exists in this source archive. Treat it as configuration that may contain project identifiers and API restrictions; review it before publishing this fork. If you want separate WavyMusic analytics/crash reporting, create your own Firebase project and replace it with your own config. Do not share private service credentials. The project can conditionally apply Google Services / Crashlytics when that file exists; verify the exact variant builds in your environment.

## Rebranding notes

- The Android app display name is WavyMusic.
- Internal package names and the application ID remain unchanged on purpose. Changing them is a separate migration that can break Firebase, deep links, saved app data, and update compatibility.
- Resource strings and project documentation have been rebranded where practical. Upstream URLs, package identifiers, dependency names, and protocol/API identifiers were preserved.
- No original project files were intentionally deleted.

## Troubleshooting

- **SDK not found:** create/update `local.properties` with the SDK path.
- **Gradle/JDK error:** select JDK 21 as the Gradle JDK and sync again.
- **Dependency download error:** check internet access and try sync/build again.
- **Signing error:** build the debug APK first; configure release signing only after that works.

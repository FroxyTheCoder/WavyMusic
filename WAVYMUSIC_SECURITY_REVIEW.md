# WavyMusic — Static Security Review

## Scope and limitations

A static review was performed on the supplied source archive. This is **not** a certified antivirus scan, sandbox execution, dependency vulnerability audit, or proof that the project is malware-free. No project code was removed. Findings below distinguish expected app behavior from items worth verifying before release.

## Results

- No obvious `Runtime.getRuntime().exec(...)` or `ProcessBuilder(...)` usage was found in the scanned Kotlin/Java/XML/Gradle/JS/Python/shell source.
- No obvious device-admin or accessibility-service permission was found in the main manifest.
- No clear malware dropper pattern was established from the static checks performed. The archive has many third-party dependencies, bundled native/model assets, and WebView/JavaScript code, so static text searches cannot establish that every binary or dependency is safe.
- The project includes normal music-app capabilities that explain several permissions: internet/network access, audio/media reading, microphone/song recognition, Bluetooth/casting, foreground playback, wake lock, and boot-completed handling. Review Android permission prompts and feature use on-device.
- `REQUEST_INSTALL_PACKAGES` appears in the main manifest, while the FOSS manifest removes it. The codebase has an updater-related source path. Verify the GMS build's updater behavior and whether this permission is still required before publishing; it was not removed automatically because the request was to preserve code.
- WebView JavaScript is enabled in several parts of the app (login, token/cipher/PO-token solving). This can be legitimate for the app's integrations, but it deserves careful review of allowed content, bridge exposure, and navigation restrictions.
- A Discord integration explicitly describes extracting a Discord token to set account status. Treat tokens as highly sensitive; do not paste or share them, and consider disabling this feature if you do not fully trust its implementation. This is a privacy / account-security concern, not by itself proof of malware.
- `app/build.gradle.kts` contains hard-coded Last.fm API key/secret values. These may be public-client credentials, but a secret embedded in an APK is extractable; rotate/restrict them if they are yours or still active.
- `gradle.properties` contains `FLOW_NEURO_API_KEY=dummy_key`, which appears to be a placeholder, not a usable secret.
- `app/google-services.json` is included. Review it before publishing; use your own Firebase project for an independent WavyMusic distribution.
- Build configuration pulls dependencies from Google Maven, Maven Central, JitPack, and an Aliyun mirror. For release builds, review dependency provenance and run dependency vulnerability checks.

## Recommended checks before release

1. Run a reputable antivirus scan on the ZIP and resulting APK on your own machine.
2. Run Android Studio's lint checks and Gradle dependency vulnerability scanning; inspect transitive dependencies and pinned Git dependencies.
3. Build from a clean checkout with current, trusted Android Studio/JDK/SDK tools.
4. Review all permissions and WebView/token-handling code, especially the Discord token integration and updater-related code.
5. Check secrets/configuration, replace Firebase configuration if appropriate, and avoid committing signing keys or private credentials.
6. Install and test the debug APK on a spare/test device before using a release APK.

## What was changed

- App display name changed from Echo Music to WavyMusic.
- User-facing resource text and project documentation were rebranded where practical.
- Gradle root project name changed to WavyMusic.
- Package/application IDs, source code logic, assets, dependencies, and existing files were preserved. No original files were deleted.

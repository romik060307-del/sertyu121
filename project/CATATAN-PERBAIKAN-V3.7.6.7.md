# YMOR V3.7.6.7 — Fix unresolved navigator / Screen in MobileApp

## Diagnosis from the latest GitHub Actions log
- Native Opus compilation now succeeds for both `arm64-v8a` and `armeabi-v7a`; the log reaches all 149 Ninja steps and links `libopusV2JNI.so` for each ABI.
- The build then fails during `:shared:compileAndroidMain` at `shared/src/commonMain/kotlin/com/metrolist/shared/ui/mobile/MobileApp.kt:1236`.
- The failing expression referenced `navigator.navigate(Screen.Recognition)` from `commonMain`. `navigator` and the Android navigation host are not in scope in this shared composable; the `Screen` route belongs to the separate navigation host.

## Change in this package
- Added a platform callback parameter to `MobileApp`: `onRecognizeMusicClick: () -> Unit = {}`.
- Replaced the direct reference to `navigator` / `Screen` with the injected callback.
- The iOS `MobileApp` call site remains source-compatible through the no-op default because the Android microphone-recognition screen is platform-specific. Android's existing `MetrolistApp` recognition navigation is not changed.
- No Opus/CMake or Android SDK timestamp workaround was changed in this revision.

## Verification and remaining limitation
- Static source check confirms the invalid `navigator.navigate(Screen.Recognition)` reference is removed from `MobileApp.kt`, and the callback declaration and use are present.
- The Gradle wrapper could not be run in this environment because it could not resolve `services.gradle.org` (DNS / network unavailable).
- Therefore this source fix is prepared, but a successful APK build must still be confirmed by the next GitHub Actions run.
- The duplicate `WRITE_EXTERNAL_STORAGE` manifest warning shown in the log is unrelated to the Kotlin compilation failure and is not fatal in that run.

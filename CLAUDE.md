# RDM Eq

10-band system equalizer for BYD DiLink 5 (Song L); processes other apps' audio sessions.
Package `com.rdm.eq`. Kotlin, Jetpack Compose. minSdk 28 · targetSdk 35 · Gradle wrapper only.

## Where things are (`app/src/main/java/com/rdm/eq/`)
- `EqController.kt` – main EQ logic
- `audio/`, `dsp/` – audio-effect engine, 10 points → 31-band curve
- `service/` – background service / audio session tracking
- `data/`, `model/` – presets and settings
- `update/` – in-app updates from GitHub Releases (`RDM-Eq-releases` for the bridge build and later builds)
- `ui/` – Compose screens
- `testplayer/` – separate diagnostic test-player app
- UI/presets mirror RDM Player's equalizer: see `docs/EQUALIZER_SYNC.md` before changing them.

## Commands
- Build: `./gradlew :app:assembleDebug`
- Release: `scripts/release.sh X.Y.Z docs/release-notes/vX.Y.Z.md` (see `RELEASING.md`)

## Hard rules
- This repo is PUBLIC. Never commit `keystore/`, `*.jks`, `keystore.properties`, `local.properties`, or any secret.
- `applicationId` and the signing key must never change.
- Version lives only in `version.properties`; `VERSION_CODE` must increase every release.

## The car (verified 2026-11-12, details in RDM-EV-Monitor `docs/COMPATIBILITY.md`)
- BYD Song L DiLink 5.0, Android 12L (API 32), screen 1920×1080 at 240 dpi = **1280×720 dp**.
- Hardware: Qualcomm SoC, platform `lahaina` (Snapdragon 888 / SM8350 family; exact model unconfirmed, check `adb shell getprop ro.soc.model`), arm64 (`arm64-v8a`), CAN FD bus.
- No Android Automotive library (`android.car` absent); BYD SDK reads are signature-locked to BYD apps.

## How to work
- Change only what the task asks. No refactors unless asked.
- Don't read files unrelated to the task.
- Reply with the changed parts only, not whole files.
- Talk to me in Egyptian Arabic; code and comments in English.

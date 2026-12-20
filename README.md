# RDM Eq — 10-band equalizer for BYD DiLink 5

RDM Eq is an Android equalizer built for the BYD Song L EV head unit (DiLink 5). It processes real audio
through Android's own audio-effect engine. It works on **audio from other apps** whenever that app
tells Android which audio session it is playing on. Spotify and most music players do this.

![Equalizer](docs/screenshots/equalizer.png)

> **Read [COMPATIBILITY_REPORT.md](COMPATIBILITY_REPORT.md) before installing.** It explains what works,
> what was tested, what cannot be tested without the car, and a 20-minute test plan for the vehicle.

## Source and downloads

`ramyadmin-BYD/RDM-Eq` is the **public source repository** and hosts the public GitHub Releases used by the in-app updater. The source `main` at `a336f49` declares version 1.3.0 (version code 5) in [version.properties](version.properties).

[Latest published release v1.3.0](https://github.com/ramyadmin-BYD/RDM-Eq/releases/tag/v1.3.0) was published on 2026-11-09 (UTC). For installation, download `RDM-Eq-1.3.0.apk` from that release. It also lists `SHA256SUMS.txt` and the updater manifest `rdm-eq-update.json`. The source and public release metadata were checked on 2026-12-20. APK contents, signing and vehicle behavior were not independently checked during this documentation review.

- `app/` contains the equalizer source. Use the debug build for development and testing.
- `testplayer/` contains the separate diagnostic audio-session app.

## Features

Since 1.3.0 the equalizer matches **RDM Player**'s equalizer (layout, faders, presets, enhancement curves),
but keeps RDM Eq's own engine that works on other apps' audio. See [docs/EQUALIZER_SYNC.md](docs/EQUALIZER_SYNC.md).

- **Ten bands** at 31, 62, 125, 250, 500 Hz, 1, 2, 4, 8 and 16 kHz, from −12 to +12 dB in 0.5 dB steps.
  Each band has **+ / −** buttons above an RDM Player-style fader. Drag or tap the fader to set it, double-tap it to reset to 0.
  The engine turns the 10 points into a smooth 31-band curve (log-frequency interpolation).
  Curves and presets saved by 1.0/1.1 (7 bands) are converted automatically when you update.
- **Live frequency-response graph** of what is actually applied (bands + bass/treble/loudness + preamp).
- **Preamp** (−12…+12 dB) with **Auto headroom**, which automatically lowers the level by the largest boost so the EQ never adds clipping.
- **Clipping warning** whenever the settings can push peaks above 0 dB.
- **Limiter** at −1 dBFS (Dynamics Processing engine).
- **Bass enhancement** (0–100 %, up to +8 dB at 31 Hz; content below 30 Hz is tapered to protect speakers) and
  **treble enhancement** (0–100 %, up to +8 dB at 16 kHz). Same curves as RDM Player.
- **Loudness** (0 to +10 dB of gain held under the limiter) and **Volume normalization** (gentle compressor). Dynamics Processing engine only.
- **Loudness compensation** that follows Android's media volume (see limitations).
- **Left/right balance** on stereo streams. It only ever turns one side down.
- **21 built-in presets**: RDM Player's eleven with identical values (Flat, Rock, Pop, Jazz, Classical, Electronic, Hip-Hop,
  Vocal, Acoustic, Bass Boost, Treble Boost), then RDM Eq's in-car presets: BYD Factory Sound Reference (neutral; does not imitate
  BYD's unpublished DSP), Balanced, Podcast and Speech, EDM, Deep Bass, Bass Punch, Treble Clarity, Night Driving, Highway Driving, Audiophile.
- Edit any preset, save it back, and **restore** built-ins to their originals. **Custom presets** can be saved, renamed and deleted.
  **Export/import** presets as JSON (e.g. via USB stick).
- **Settings persist** across app restarts and reboots. You can choose a default startup preset or keep the last used one.
- **Automatic start after boot** (optional) with a background service that keeps listening for media apps.
- **Audio Status screen**: backend, every attached audio stream (effect created / has control / enabled / parameters read back / playing),
  effects this unit supports, device and firmware info, permissions, known limitations, and a log you can copy.
- **Built-in test signal** (pink noise or a bass + hi-hat loop) to hear the engine work on the head unit itself.
- Adapts to landscape (car), portrait (rotating screens) and small screens. Dark and light themes are included.
- **In-app updates from GitHub Releases** (1.1.0+): Check for Updates in Settings/About, automatic check (max every 12 h),
  release notes, download progress with resume, SHA-256 + signing-certificate verification, Android's own install
  confirmation. Presets and settings are kept. Optional beta channel.
- **About screen** with developer credit, installed version, build number and update status.
- Works offline. The only network use is reading GitHub Releases for updates over HTTPS: no analytics, ads or accounts.

| Presets | Sound | Status | Settings |
|---|---|---|---|
| ![](docs/screenshots/presets.png) | ![](docs/screenshots/sound.png) | ![](docs/screenshots/status.png) | ![](docs/screenshots/settings.png) |

## Build

Requirements: JDK 17+ (Android Studio's bundled JBR works) and the Android SDK with platform 35.

```bash
./gradlew :app:testDebugUnitTest      # 47 unit tests
./gradlew :app:assembleDebug          # app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:assembleRelease        # app/build/outputs/apk/release/app-release.apk (needs keystore.properties)
```

You can also open the `RDMEq` folder in Android Studio and press Run.

Toolchain used: Gradle 8.14.3, Android Gradle Plugin 8.13.2, Kotlin 2.2.10, Compose BOM 2025.04.00,
compileSdk/targetSdk 35, **minSdk 28** (Android 9, required for the Dynamics Processing effect; DiLink 5 is Android 13).

## Updates and releases

- Downloads and updater releases: [RDM Eq GitHub Releases](https://github.com/ramyadmin-BYD/RDM-Eq/releases).
- How to publish a new version: [RELEASING.md](RELEASING.md) (one command: `scripts/release.sh`).
- Updating from **1.0.0**: that version has no in-app updater. Download the published APK and install it manually. Versions **1.1.0 and later** can use **Check for Updates**.
- Android **always asks the user to confirm** an update; apps can't install themselves silently. The first time, Android also asks
  you to allow RDM Eq to "install unknown apps". If a BYD firmware hides that setting, install the APK from the release page via USB instead.

### "Harmful app blocked" (Google Play Protect)
Devices with Google Play services may warn about or block RDM Eq because it is new and can install its own updates.
See [docs/PLAY_PROTECT.md](docs/PLAY_PROTECT.md) for why, what 1.2.0 changed, and a ready-to-paste appeal to Google.

## Signing

Android requires the update APK to match the installed app's package and signing certificate. Export your presets before any uninstall. Maintainers should follow [RELEASING.md](RELEASING.md) for signing, versioning through `version.properties` and publishing. Keep signing material outside the public repository.

## Installing on the BYD DiLink 5 head unit

BYD does not officially support installing your own apps. The routes below are reported by owners and vary by firmware.
None of them were verified on a real car for this project.

1. **Park the car.** Copy `RDM-Eq-1.3.0.apk` from the [published release](https://github.com/ramyadmin-BYD/RDM-Eq/releases/tag/v1.3.0) to a FAT32/exFAT USB stick.
2. Plug it into a USB-A data port and open the APK from DiLink's file manager / media browser.
   If DiLink asks, allow that app to install unknown apps.
3. If the file manager won't open APKs, owners report two other routes:
   - downloading the APK in the head unit's browser and opening the download;
   - on some firmware, using a third-party "installer" app or USB-debugging (adb), only where the firmware permits.
   Some DiLink 5.0 builds are reported to block sideloading completely.
4. Open **RDM Eq**, allow notifications (this keeps the engine visible and alive), and on the **Status** tab
   tap **Request** next to battery optimisation if offered.
5. Run the vehicle test plan in [COMPATIBILITY_REPORT.md](COMPATIBILITY_REPORT.md).

A BYD over-the-air update may remove sideloaded apps or reset their permissions. Export your presets (Settings → Export presets) after you set them up.

## Project layout

```
app/src/main/java/com/rdm/eq/
  model/      EqBands, Preset + 18 BuiltInPresets, AudioSettings
  dsp/        CurveMath: interpolation, headroom, clipping, band mapping (pure Kotlin, unit-tested)
  data/       KeyValueStore, PresetRepository (custom/override/export/import), SettingsRepository
  audio/      AudioEngine (session manager), DynamicsProcessingBackend, LegacyEqualizerBackend,
              AudioCapabilities (runtime probe), PlaybackMonitor, TestSignalPlayer
  service/    EqService (foreground), SessionBroadcastReceiver, BootReceiver
  ui/         MainActivity, theme, components (faders, curve), screens/*
  EqController.kt   single source of truth between UI, storage and audio engine
app/src/debug/      adb-only test hook (not in the release APK)
app/src/test/       26 JVM unit tests
testplayer/         diagnostic third-party "media app"
```

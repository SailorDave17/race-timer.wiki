# Building & Contributing

## Requirements

- **Android Studio Hedgehog (2023.1) or newer**, or **VS Code** with the *Gradle for Java* and *Kotlin* extensions
- Android SDK with:
  - Wear OS emulator image — API 30 / Wear OS 3.5+
  - Build-tools 34
- JDK compatible with AGP 8.2 (JDK 17 is the usual choice)

A `race-timer.code-workspace` file is checked in for VS Code users.

## Clone

```bash
git clone https://github.com/SailorDave17/race-timer.git
cd race-timer
```

The default branch is **`develop`**.

## Gradle tasks

```bash
# Build the Wear OS debug APK
./gradlew :wear:assembleDebug

# Run shared-module unit tests (JVM only — no device or emulator needed)
./gradlew :shared:test

# Install on a connected Wear OS device or emulator
./gradlew :wear:installDebug
```

`:shared:test` is the fast feedback loop. Because the timer engine has no Android UI dependency, the entire timing core — sequences, cue scheduling, sync rounding, persistence round-trips — runs on the JVM in seconds. Run it before every commit; it will catch far more than the emulator will.

## Working in VS Code

Install the *Gradle for Java* and *Kotlin* extensions. Run tasks from the Gradle sidebar or straight from the terminal with `./gradlew`.

One caveat: VS Code has no AVD manager. Launch Android Studio once to create a Wear OS virtual device, after which you can start the emulator from the command line and never open Studio again if you'd rather not.

## Testing on hardware

Emulators are fine for layout and navigation work, but they are not adequate for the things this app is actually about. Haptic patterns, sunlight legibility, and doze-mode behaviour all need a real watch.

To enable ADB on a Wear OS device: **Settings → System → About → Build number**, tap seven times, then **Settings → Developer options → ADB debugging**. Add **Debug over Wi-Fi** if you'd rather not tether the watch.

Anything touching timing, backgrounding, or feedback should get a hardware pass before it merges — ideally including one full sequence run with the screen off.

## What to work on

Open issues are tracked on the [issues board](https://github.com/SailorDave17/race-timer/issues). Two areas stand out for new contributors:

**Custom sequence UI (V1.1).** The engine is implemented and unit-tested; what's missing is the watch-side authoring and preset-saving UI. High value, and the risky half is already done.

**Settings surface (V1.1).** Round-down sync toggle, mute and haptics preferences. Self-contained, and each is genuinely useful on the water.

Also on the near roadmap: Wear Tile and complication, then the V1.2 phone companion.

## Conventions

- Branch from `develop`; open pull requests back into `develop`.
- **Keep `shared` free of Android UI dependencies.** This is the constraint that makes the timing core testable without a device. If a change seems to need Compose or Android UI types in `shared`, the concern probably belongs in `wear`.
- **Cover engine changes with JVM tests.** Anything touching `TimerEngine.kt` or `RaceSequence.kt` should arrive with tests in `shared/src/test/`.
- **Treat the monotonic anchor as load-bearing.** Wall-clock time is a fallback for post-reboot recovery only. Introducing `System.currentTimeMillis()` into the live countdown path reintroduces exactly the NTP and clock-change bugs the design exists to prevent. See [Architecture](Architecture) for the reasoning.
- **Don't silently upgrade best-effort state to authoritative.** The post-reboot recovery path prompts for a Sync confirmation on purpose.

CI runs from `.github/workflows`. Check the [Actions tab](https://github.com/SailorDave17/race-timer/actions) for what's currently enforced on pull requests.

## Related

- [Architecture](Architecture) — module boundaries and the timing design
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — includes build-side gotchas

# Building & Contributing

## Requirements

- **Android Studio Hedgehog (2023.1) or newer**, or **VS Code** with the *Gradle for Java* and *Kotlin* extensions
- **JDK 17** — AGP 8.2 refuses to run on anything lower
- Android SDK with:
  - Wear OS emulator image — API 30 / Wear OS 3.5+
  - Build-tools 34

`:shared` declares a **JVM 8 toolchain**, which is rarely installed. `settings.gradle.kts` registers the Foojay resolver so Gradle downloads a matching JDK rather than failing with *No matching toolchains found*.

A `race-timer.code-workspace` file is checked in for VS Code users.

## Clone

```bash
git clone https://github.com/SailorDave17/race-timer.git
cd race-timer
```

The default branch is **`develop`**, and it is also the integration branch — branch from it, and open pull requests back into it.

## Gradle tasks

```bash
# Run shared-module unit tests (JVM only — no device or emulator needed)
./gradlew :shared:test

# Build the Wear OS debug APK
./gradlew :wear:assembleDebug

# Install on a connected Wear OS device or emulator
./gradlew :wear:installDebug
```

`:shared:test` is the fast feedback loop. Because the timer engine has no Android dependency, the entire timing core — sequences, cue scheduling, sync rounding, waveform rendering, restore rules, screen policy — runs on the JVM in seconds. Run it before every commit; it will catch far more than the emulator will.

## CI

[`.github/workflows/ci.yml`](https://github.com/SailorDave17/race-timer/blob/develop/.github/workflows/ci.yml) runs on every push and pull request to `develop` and `main`. The gate is exactly two steps:

```
./gradlew :shared:test
./gradlew :wear:assembleDebug
```

Notes on the workflow, since they explain some non-obvious choices:

- **Two JDKs are installed, 8 and 17.** AGP needs 17; `:shared` declares a JVM 8 toolchain. 17 is listed last so it becomes `JAVA_HOME` and runs Gradle itself, and `-Porg.gradle.java.installations.fromEnv=JAVA_HOME_8_X64` points Gradle at the other.
- **`validate-wrappers: true`.** The wrapper jar is a binary committed to the repo, so it's checked against published Gradle checksums on every run rather than trusted.
- The test report uploads **on failure only** — failure is when it's worth reading. The debug APK uploads every run.

There is **no lint step** and no `wear` test task; the two commands above are the whole gate.

> **Watch out for a stale Gradle file-watcher.** It can report `BUILD SUCCESSFUL` on a suite it never compiled — `compileTestKotlin UP-TO-DATE` on a file edited seconds earlier. If a test result looks too good, re-run with `--no-watch-fs --rerun-tasks` and confirm execution from the test-results XML. This is the failure mode to fear, because it fails with a *pass*.

## Working in VS Code

Install the *Gradle for Java* and *Kotlin* extensions. Run tasks from the Gradle sidebar or straight from the terminal with `./gradlew`.

One caveat: VS Code has no AVD manager. Launch Android Studio once to create a Wear OS virtual device, after which you can start the emulator from the command line and never open Studio again if you'd rather not.

## Testing on hardware

Emulators are fine for layout and navigation work, but not for the things this app is actually about. Haptics, sunlight legibility, audio routing, and doze behaviour all need a real watch. Anything touching timing, backgrounding, or feedback should get a hardware pass before it merges — ideally including one full sequence run with the screen off.

Full deploy procedure, including the adb pairing trap that costs everyone an hour: [`docs/watch-setup.md`](https://github.com/SailorDave17/race-timer/blob/develop/docs/watch-setup.md).

### Instruments lie in both directions

Two findings from this project that are worth carrying into any hardware check here:

- **A physical watch's `screencap` returns the *unmasked* square framebuffer**, so content drawn where the round display has no pixels shows up as if on screen. The emulator composites the bezel mask, so for edge-adjacent layout **the emulator is the faithful instrument**. Clip a device screenshot to `radius = width/2` yourself before judging a layout by it.
- **An instrument you built measures what it measures.** A cue log once showed `lateMs=0` and 400/400 ms dispatches while the watch was audibly wrong — it was timing the *call*, not the sound. Ask which of your numbers would change *if the feature produced nothing at all*.

Ask what an instrument **cannot represent**, rather than whether it's real hardware.

## Conventions

- **Branch from a freshly-fetched `develop`**; open pull requests back into `develop`. Use `feature/<issue>-<description>` — `feature/` even for defects.
- **Keep `shared` free of Android dependencies.** This is the constraint that makes the timing core testable without a device. If a change seems to need Compose or Android types in `shared`, the concern probably belongs in `wear`.
- **Cover engine changes with JVM tests.** Anything touching `shared/` should arrive with tests beside it.
- **Treat the monotonic anchor as load-bearing.** Wall-clock time is a fallback for post-reboot recovery only. Introducing `System.currentTimeMillis()` into the live countdown path reintroduces exactly the NTP and clock-change bugs the design exists to prevent.
- **Don't silently upgrade best-effort state to authoritative.** The post-reboot path prompts for a Sync confirmation on purpose.
- **Never substitute a plausible default for an unresolvable id.** `resolve` returns null so the caller has to decide and say so on screen. Falling back *was* the bug.
- **If a rule is about to be written twice, put it in `shared/` instead.** Several files there exist precisely because a duplicated rule drifted — one of them was written out **inverted** in two methods of the same class. See [Architecture](Architecture#shared-is-also-where-duplicated-rules-go-to-be-made-assertable).
- **Use `Refs #N`, not `Closes #N`**, unless the PR genuinely completes the issue. Several issues here outlived the PR that addressed most of them.

### Prove a new test can fail

A test that passes on its first run has told you nothing. Break what it guards, confirm it goes red, revert.

Three ways that has gone wrong in this repo, all worth checking for:

- **A mutation that reddens half the suite proves coupling, not coverage.** The useful signal is a small, specific set going red.
- **Mutate the *configuration*, not only the code.** Anything a test's meaning rests on — a timezone, a fixture path, a feature flag — is a mutation target. Code-only mutation certifies the assertions and says nothing about the ground they stand on.
- **Watch for a test that can't fail at all.** One asserted an ordering between two constants the product always keeps apart, so it was vacuous at every legal value. Another computed its expected value *from the code under test*, so it passed whichever way both were wrong. Name expected values outright — having to edit that list when a case is added *is* the assertion working.

## What to work on

Open issues are on the [issues board](https://github.com/SailorDave17/race-timer/issues). The current push is [**epic #66**](https://github.com/SailorDave17/race-timer/issues/66) — getting the app into Google Play internal testing.

**The critical path:**

| Issue | Why it blocks |
| --- | --- |
| [#68](https://github.com/SailorDave17/race-timer/issues/68) — **shipped** | AGP 8.2.2 → 8.6.1 and the Gradle wrapper to 8.9. `compileSdk = 35` needed AGP 8.6+, so this was the prerequisite for [#69](https://github.com/SailorDave17/race-timer/issues/69). Kept here for the **ordering** trap it recorded, which applies to the next bump too — raise `distributionUrl` by hand *first*, then run the wrapper task, or configuration fails and you cannot run it at all |
| [#69](https://github.com/SailorDave17/race-timer/issues/69) | `compileSdk`/`targetSdk` 35, required by **2026-08-31** to keep shipping updates. Wear OS is a carve-out from the general Play target-API rule; the weaker API-34 rule you'll find first doesn't apply |
| [#70](https://github.com/SailorDave17/race-timer/issues/70)–[#81](https://github.com/SailorDave17/race-timer/issues/81) | Release build, keystore, icons, listing, screenshots, privacy policy, declarations |

**Good standalone work:**

- [#95](https://github.com/SailorDave17/race-timer/issues/95) / [#96](https://github.com/SailorDave17/race-timer/issues/96) — cues silenced by vibrate mode, and warning the sailor before the start. The highest-impact on-water defect open.
- [#13](https://github.com/SailorDave17/race-timer/issues/13) — the Tier 2 blocking-notice surface. The design is already written in `docs/message-surface.md`, including a per-condition tier assignment, so this is implementation against a spec.
- [#16](https://github.com/SailorDave17/race-timer/issues/16) — battery baseline over a full session. Nothing has measured it.

Further out: named custom presets, a round-down sync toggle, a Wear Tile and complication, and rolling/chained starts.

## Related

- [Architecture](Architecture) — module boundaries and the timing design
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ#building-and-deploying) — build and deploy gotchas

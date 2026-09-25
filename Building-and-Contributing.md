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
# Shared timing engine — JVM only, no device or emulator needed
./gradlew :shared:test

# Install on a connected device or emulator
./gradlew :wear:installDebug
./gradlew :phone:installDebug
```

**The tasks CI runs are not listed here** — see [CI](#ci) for how to derive them. This block used to list most of them, and by 2026-09-25 it had fallen behind by `:phone:bundleRelease` (#211) while every task it did name still ran and passed, which is the failure [#273](https://github.com/SailorDave17/race-timer/issues/273) removed from the repo's acceptance criteria.

There are **four** Gradle modules, not the two this section described until #246: `shared` (the pure-JVM timing engine), `shared-android` (the audio and haptic leaf managers, shared by both apps), `wear` (the watch app), and `phone` (the standalone phone app). `./gradlew projects` is the answer that cannot go stale; the list in this sentence can.

`:shared:test` is the fast feedback loop. Because the timer engine has no Android dependency, the entire timing core — sequences, cue scheduling, sync rounding, waveform rendering, restore rules, screen policy — runs on the JVM in seconds. Run it before every commit — or run [the local gate](#the-local-gate), which runs it for you along with the other fast checks.

## CI

[`.github/workflows/ci.yml`](https://github.com/SailorDave17/race-timer/blob/develop/.github/workflows/ci.yml) runs on every push and pull request to `develop` and `main`.

**Read the step list off that file, not off this page.** This section used to enumerate it, and had fallen four steps behind: `:wear:bundleRelease` joined the gate in #129, the two `:phone` steps in #197, and `:wear:testDebugUnitTest` in #160, while this page still said the gate was two commands and that there was no `wear` test task. None of that failed loudly — see [Why this page drifts](#why-this-page-drifts) — so the enumeration is gone rather than corrected a fifth time.

To get the list without copying it, derive it from the file:

```bash
grep -nE '^\s+run:' .github/workflows/ci.yml
```

Every line is a step. A `run: |` line is a block, so read the lines beneath it. It keys on `run:` rather than on `./gradlew` because a pattern on the commands would drop the Python checks, which is the same failure one level down ([#273](https://github.com/SailorDave17/race-timer/issues/273)).

What the workflow file does not explain about itself:

- **Three JDKs are installed: 8, 21 and 17.** AGP needs 17; `:shared` declares a JVM 8 toolchain; `:phone`'s unit tests launch on 21 (Robolectric at SDK 36 requires it — [#275](https://github.com/SailorDave17/race-timer/issues/275)). 17 is listed last so it becomes `JAVA_HOME` and runs Gradle itself; `-Porg.gradle.java.installations.fromEnv=JAVA_HOME_8_X64` points Gradle at the JVM-8 toolchain, and the `:phone` test step alone adds `JAVA_HOME_21_X64`.
- **`validate-wrappers: true`.** The wrapper jar is a binary committed to the repo, so it's checked against published Gradle checksums on every run rather than trusted.
- **Robolectric's `android-all` jars get their own cache step.** They land in `~/.m2`, outside the Gradle caches the setup action restores, and two modules now pull them — so an uncached runner would download about 100 MB before either test step could start.
- **The release bundle is built, and built unsigned — in this workflow.** That step is where R8 runs, so shrinker breakage fails the run instead of surfacing whenever somebody next builds a release by hand — which is how it surfaced the first time. The PR-gate workflow has no `keystore.properties`, so its bundle is unsigned and no secret reaches that runner. Since [#81](https://github.com/SailorDave17/race-timer/issues/81) shipped (PRs [#270](https://github.com/SailorDave17/race-timer/pull/270)/[#271](https://github.com/SailorDave17/race-timer/pull/271)), the separate `release.yml` — tag-triggered or run by hand — is the deliberate exception: it materialises the upload keystore from four repo secrets outside the checkout, asserts the certificate fingerprint against `docs/release-signing.md` before Play is touched, and publishes the signed bundle to the Play internal-testing track.
- Test reports upload **on failure only** — failure is when they're worth reading. The debug APKs upload every run.

There is **no lint step.** That is a deliberate decision (2026-08-02), not an omission waiting to be fixed, and it is worth knowing what it costs: a colour or a constant duplicated across modules is caught by review or not at all.

### The local gate

`githooks/pre-push` refuses a push to `develop`, `main` or `master` outright — no check can earn one, because those branches are entered by a pull request merged in the GitHub UI. This repo grants no branch a direct push, so on any other branch the hook exits without running anything. **The checks run on a hand run**, and that is the gate to use before committing:

```bash
git config core.hooksPath githooks   # once per clone, then verify:
git config core.hooksPath            # must print: githooks

sh githooks/pre-push                 # the gate
```

The commands are one per line in [`githooks/checks`](https://github.com/SailorDave17/race-timer/blob/develop/githooks/checks), with a comment beside each saying why it is or is not there. They are deliberately a subset of CI — the fast test tasks, not the assemble and bundle steps, because a gate slow enough to be worth skipping gets skipped.

Two things about it are worth being told rather than discovering:

- **`core.hooksPath` lives in `.git/config`, which is not tracked.** A fresh clone runs none of this and produces no error and no output — every push simply succeeds, exactly as it would with the hook working and the checks passing. Verify by printing the config, never by pushing, because a successful push is what both states look like.
- **The hand run only became real on 2026-08-14 (#160).** This repo was carrying a copy of the hook from before hand-run support existed, and `sh githooks/pre-push` fell straight through it — printing nothing, running nothing, exiting 0. For a week the documented gate reported success without checking anything.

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

Open issues are on the [issues board](https://github.com/SailorDave17/race-timer/issues). The current push is
[**epic #196**](https://github.com/SailorDave17/race-timer/issues/196) — the phone console and the watch pair. Distribution
([epic #66](https://github.com/SailorDave17/race-timer/issues/66)) is down to its last stories: the closed-test clock
([#80](https://github.com/SailorDave17/race-timer/issues/80)) and the phone-side store work ([#213](https://github.com/SailorDave17/race-timer/issues/213), [#214](https://github.com/SailorDave17/race-timer/issues/214), [#224](https://github.com/SailorDave17/race-timer/issues/224)). The other live thread is
[epic #191](https://github.com/SailorDave17/race-timer/issues/191), crossing the toolchain to AGP 9.

**The toolchain path — all shipped, kept for the traps it recorded:**

| Issue | Why it blocks |
| --- | --- |
| [#68](https://github.com/SailorDave17/race-timer/issues/68) — **shipped** | AGP 8.2.2 → 8.6.1 and the Gradle wrapper to 8.9. `compileSdk = 35` needed AGP 8.6+, so this was the prerequisite for [#69](https://github.com/SailorDave17/race-timer/issues/69). Kept here for the **ordering** trap it recorded, which applies to the next bump too — raise `distributionUrl` by hand *first*, then run the wrapper task, or configuration fails and you cannot run it at all |
| [#69](https://github.com/SailorDave17/race-timer/issues/69) | `compileSdk`/`targetSdk` 35, required by **2026-08-31** to keep shipping updates. Wear OS is a carve-out from the general Play target-API rule; the weaker API-34 rule you'll find first doesn't apply |
| [#70](https://github.com/SailorDave17/race-timer/issues/70)–[#81](https://github.com/SailorDave17/race-timer/issues/81) | Release build, keystore, icons, listing, screenshots, privacy policy, declarations |

**Good standalone work:**

- [#100](https://github.com/SailorDave17/race-timer/issues/100) / [#121](https://github.com/SailorDave17/race-timer/issues/121) — the max-brightness override caps around 600 nits and ignores the light sensor, and the sun-legibility audit behind it is unfinished. The highest-impact on-water defect open.
- [#301](https://github.com/SailorDave17/race-timer/issues/301) — a three-line Tier 3 notice squeezes Sync and Stop to 81 px pills mid-race. What #233's watch measurement found once the clipping was fixed.

#233, #266 and #273 stood here until they shipped on 2026-09-25, and #95, #96, #13 and #16 before them, between 2026-08-11 and 2026-08-16.

Further out: named custom presets, a Wear Tile and complication, and rolling/chained starts.

## Why this page drifts

**This wiki is a separate git repository** — `https://github.com/SailorDave17/race-timer.wiki.git`. Not a branch of the main repo, not a directory in it, not a submodule. Nothing that catches drift in the code can reach it: it appears in no `git status`, no pull-request diff, no CI run and no review, and there is no pull-request flow for it at all. The only way to change a page is to clone that repo and push.

That asymmetry is the whole explanation for this page having gone four steps stale about a gate that is verified on every single push, and it is why it will happen again. Two habits are worth more than a promise to remember:

- **Prefer a link to a copy.** Where the repo already holds the truth — the workflow file, `githooks/checks`, `README.md`, `docs/` — link to it rather than restating it here. A link cannot be stale about a step count.
- **Check the wiki explicitly whenever docs are in scope.** "Update the docs" does not reach it, and a clean `git status` in the main repo is not evidence about it.

```bash
git clone https://github.com/SailorDave17/race-timer.wiki.git
cd race-timer.wiki
# edit, then publish — there is no review step, so read it twice
git push origin master
```

## Related

- [Architecture](Architecture) — module boundaries and the timing design
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ#building-and-deploying) — build and deploy gotchas

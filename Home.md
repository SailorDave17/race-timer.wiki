# Race Timer

A precise, glanceable start-sequence timer for sailboat racing that runs **standalone on a Wear OS watch** — no phone required on the water.

Race Timer exists to solve one problem well: you are on the rail, the Race Committee has just dropped a flag, and you need to know exactly how long until the gun without squinting at a phone or fumbling with a stopwatch. The watch counts down, buzzes the signals you'd otherwise be straining to hear, and lets you snap the clock back into alignment with a single tap.

It also runs the other side of the start line. **Race-manager modes** are voiced for whoever is *sounding* the signals rather than counting them, keep running after the gun as an elapsed-time race clock, and can be started in step with an external signal box.

---

## Start here

**If you sail:**

| Page | What's in it |
| --- | --- |
| [Getting Started](Getting-Started) | Installing the app, running your first sequence, what the screen and the buzzes mean |
| [Race Sequences](Race-Sequences) | All six sequences, cue-by-cue signal tables, and how Sync works |
| [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | Silent cues, screen sleep, watch rebooted mid-sequence |

**If you run races:**

| Page | What's in it |
| --- | --- |
| [Race Manager Mode](Race-Manager-Mode) | The committee sequences, the count-up race clock, and the two-stage signal-box lead-in |

**If you write code:**

| Page | What's in it |
| --- | --- |
| [Architecture](Architecture) | Module layout, the monotonic engine, cue voices, rendered audio, state persistence |
| [Building & Contributing](Building-and-Contributing) | Toolchain, Gradle tasks, CI, branch conventions |

---

## At a glance

- **Platform:** Wear OS 3.5+ (Android 11, min SDK 30), compile and target SDK 35 (watch) / 36 (phone, [#261](https://github.com/SailorDave17/race-timer/issues/261))
- **Language:** Kotlin 1.9.22, Jetpack Compose for Wear OS 1.3
- **Timing source:** `SystemClock.elapsedRealtimeNanos()` — monotonic, immune to NTP and wall-clock changes
- **Cue audio:** each cue rendered to PCM and played as one `AudioTrack` buffer, so blast lengths are exact
- **Backgrounding:** foreground service + Wear `OngoingActivity`, so the countdown survives screen-off
- **Sequences:** US Sailing 5-4-1-Go, US Sailing — Race Manager, Scholastic (ICSA), Scholastic — Race Manager, Club 3-2-1-Go, and Custom at any whole number of minutes

## Design principles

1. **The clock must never lie.** Everything is anchored to a monotonic clock. A time-zone change, an NTP correction, or a process kill does not shift the gun.
2. **Haptics before pixels.** You will be wet, in bright sun, and looking at the committee boat. The wrist buzz is the primary channel; the screen is confirmation.
3. **One tap to correct.** Human reaction time to a flag is a real error source, so correcting it is a single large button, not a menu.
4. **A tick is never a signal.** Cues counting *into* a mark are deliberately unlike the mark itself — shorter, lighter, on their own voice — because a sailor mistaking one for the other is the worst failure this app could have.
5. **Never substitute silently.** A sequence that cannot be resolved fails loudly and says so on screen. Falling back to a plausible default is how a saved Custom race came back as a US Sailing one.
6. **Standalone.** The watch is the whole product — it times a race with no phone present. The phone app ([epic #196](https://github.com/SailorDave17/race-timer/issues/196)) is itself standalone by the same rule: a committee-boat console in its own right, not a companion either side depends on.

## Where it is

Feature-complete for its own use, running on hardware, and on Google Play's **internal
testing** track since 2026-08-13 ([#79](https://github.com/SailorDave17/race-timer/issues/79)). The current push is the **phone
console** — [epic #196](https://github.com/SailorDave17/race-timer/issues/196), a committee-boat clock that pairs with the watch.
What is left of distribution is the closed-test clock ([#80](https://github.com/SailorDave17/race-timer/issues/80)) and the phone-side
store work.

| Milestone | Scope |
| --- | --- |
| **Shipped** | Six sequences including both race-manager modes, signal-box lead-in, Sync, rendered cue audio, scheduled cues, foreground service, screen policy, restore-after-kill, the standalone phone app ([epic #196](https://github.com/SailorDave17/race-timer/issues/196): module [#197](https://github.com/SailorDave17/race-timer/issues/197), race-manager count-up and End Race [#206](https://github.com/SailorDave17/race-timer/issues/206)) |
| **Play, shipped** ([#66](https://github.com/SailorDave17/race-timer/issues/66)) | Developer account, upload keystore, icon set, store listing and screenshots, privacy policy, App content declarations, and the first internal-testing build ([#79](https://github.com/SailorDave17/race-timer/issues/79), 2026-08-13) |
| **Play, what is left** | 12 closed testers and the 14-day production-access clock ([#80](https://github.com/SailorDave17/race-timer/issues/80)); phone store assets, upload and review verdict ([#213](https://github.com/SailorDave17/race-timer/issues/213), [#214](https://github.com/SailorDave17/race-timer/issues/214), [#224](https://github.com/SailorDave17/race-timer/issues/224)) |
| **Blocking that** | Nothing on the toolchain. Both prerequisites shipped: the AGP 8.2.2 → 8.6.1 / Gradle 8.9 bump ([#68](https://github.com/SailorDave17/race-timer/issues/68), closed) and `compileSdk`/`targetSdk` 35 ahead of the **2026-08-31** Wear OS deadline ([#69](https://github.com/SailorDave17/race-timer/issues/69), closed) |
| **Later** | Named custom presets, Wear Tile + complication, rolling and chained starts |

Known open defects worth knowing before you race on it are listed in [Troubleshooting & FAQ](Troubleshooting-and-FAQ#known-open-defects).

## Project links

- [Repository](https://github.com/SailorDave17/race-timer) — default branch is `develop`
- [Issues](https://github.com/SailorDave17/race-timer/issues)
- [Actions / CI](https://github.com/SailorDave17/race-timer/actions)

---

> **On-water disclaimer.** Race Timer is a training and convenience aid. The Race Committee's visual signals are the definitive start signal under the Racing Rules of Sailing; sound signals are only for attention. Always sail the flags, not the watch.

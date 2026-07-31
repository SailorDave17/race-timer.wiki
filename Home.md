Welcome to the race-timer wiki!

# Race Timer

A precise, glanceable start-sequence timer for sailboat racing that runs **standalone on a Wear OS watch** — no phone required on the water.

Race Timer exists to solve one problem well: you are on the rail, the Race Committee has just dropped a flag, and you need to know exactly how long until the gun without squinting at a phone or fumbling with a stopwatch. The watch counts down, buzzes the signals you'd otherwise be listening for, and lets you snap the clock back into alignment with a single tap.

---

## Start here

**If you sail:**

| Page | What's in it |
| --- | --- |
| [Getting Started](Getting-Started) | Installing the app, running your first sequence, what the screen and buzzes mean |
| [Race Sequences](Race-Sequences) | The three built-in sequences, their signal tables, and how the Sync button works |
| [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | Screen turned off, timer drifted, watch rebooted mid-sequence |

**If you write code:**

| Page | What's in it |
| --- | --- |
| [Architecture](Architecture) | Module layout, the monotonic timer engine, state persistence, service lifecycle |
| [Building & Contributing](Building-and-Contributing) | Toolchain, Gradle tasks, tests, branch conventions |

---

## At a glance

- **Platform:** Wear OS 3.5+ (Android 11, min SDK 30), target SDK 34
- **Language:** Kotlin 1.9, Jetpack Compose for Wear OS
- **Timing source:** `SystemClock.elapsedRealtimeNanos()` — monotonic, immune to NTP and wall-clock changes
- **Backgrounding:** Foreground service + Wear `OngoingActivity`, so the countdown survives screen-off
- **Built-in sequences:** US Sailing 5-4-1-Go (RRS 26), Scholastic / ICSA 3-minute, Club 3-2-1-Go
- **Custom sequences:** engine implemented and unit-tested; not yet exposed in the watch UI (planned for V1.1)

## Design principles

1. **The clock must never lie.** Everything is anchored to a monotonic clock. A time-zone change, an NTP correction, or a process kill does not shift the gun.
2. **Haptics before pixels.** You will be wet, in bright sun, and looking at the committee boat. The wrist buzz is the primary channel; the screen is confirmation.
3. **One tap to correct.** Human reaction time to a flag is a real error source, so correcting it is a single large button, not a menu.
4. **Standalone.** The watch is the whole product. A phone companion is a convenience, not a dependency.

## Roadmap

| Phase | Scope |
| --- | --- |
| **MVP (current)** | Standalone Wear OS app — three built-in sequences, Sync, haptics, foreground service, keep-screen-on |
| V1.1 | Custom sequence UI, named presets, round-down sync toggle, mute/haptics settings, Wear Tile + complication |
| V1.2 | Android phone companion (sequence picker, config, countdown mirror) |
| Later | Rolling / chained starts, mic airhorn auto-sync, OCS and recall handling |

## Project links

- [Repository](https://github.com/SailorDave17/race-timer) — default branch is `develop`
- [Issues](https://github.com/SailorDave17/race-timer/issues)
- [Actions / CI](https://github.com/SailorDave17/race-timer/actions)

---

> **On-water disclaimer.** Race Timer is a training and convenience aid. The Race Committee's visual signals are the definitive start signal under the Racing Rules of Sailing; sound signals are only for attention. Always sail the flags, not the watch.

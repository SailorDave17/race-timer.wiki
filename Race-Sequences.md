# Race Sequences

Race Timer ships with three built-in start sequences and a custom-sequence engine that is implemented but not yet wired into the watch UI.

A sequence is a duration plus an ordered list of **cues** — points in the countdown where the app fires a haptic pattern, a tone, and a colour change. Sequences are defined in [`shared/src/main/kotlin/com/racetimer/shared/RaceSequence.kt`](https://github.com/SailorDave17/race-timer/blob/develop/shared/src/main/kotlin/com/racetimer/shared/RaceSequence.kt); that file is the authoritative source if anything here disagrees with the app.

---

## US Sailing 5-4-1-Go (RRS 26)

The standard five-minute sequence under Racing Rules of Sailing rule 26. This is what you'll see at most club, one-design, and handicap regattas in the United States.

| Time to start | Signal | Flag |
| --- | --- | --- |
| 5:00 | Warning | Class flag up |
| 4:00 | Preparatory | P, I, Z, U or black flag up |
| 1:00 | One-minute | Preparatory flag removed (one long sound) |
| 0:00 | Start | Class flag removed |

Notes for the rail:

- The **preparatory flag** tells you which start penalties are in force. P is a plain individual recall; I, Z, U, and black each escalate what happens if you're over early. The timer doesn't know which flag is flying — that's on you to read.
- The one-minute signal is a **long** sound, which is why the haptic differs from the earlier signals.
- Under RRS 26 the sequence may be started for a later class while an earlier class is still racing. Race Timer counts one sequence at a time; chained and rolling starts are on the roadmap, not in the MVP.

---

## Scholastic / ICSA (3-minute)

The three-minute sequence used in college and high-school sailing. It's dense — the signals come thick in the last thirty seconds — which is exactly why having them on your wrist helps.

| Time to start | Sound signal |
| --- | --- |
| 3:00 | 3 long |
| 2:00 | 2 long |
| 1:30 | 1 long + 3 short |
| 1:00 | 1 long |
| 0:30 | 3 short |
| 0:20 | 2 short |
| 0:10 | 1 short |
| 0:05 | 1 short |
| 0:04 | 1 short |
| 0:03 | 1 short |
| 0:02 | 1 short |
| 0:01 | 1 short |
| 0:00 | 1 long — **Start** |

> The cue *pattern* here (3L, 2L, 1L+3S, 1L, 3S, 2S, 1S×6, 1L-Start) is taken directly from the project README. The *times* in the left column follow the standard ICSA sequence. If you're relying on exact timings, confirm against `RaceSequence.kt` before racing on them.

Scholastic starts are typically rolling — one fleet starts and the next sequence begins immediately. In the MVP you restart the timer manually for each flight.

---

## Club 3-2-1-Go

A stripped-down three-minute sequence for casual club racing, beer-can series, and practice starts. Signals at 3:00, 2:00, 1:00, and the start. No preparatory-flag semantics, no penalty flags — just a countdown everyone can follow.

| Time to start | Signal |
| --- | --- |
| 3:00 | Warning |
| 2:00 | — |
| 1:00 | One-minute |
| 0:00 | Start |

---

## Custom sequences

The engine supports arbitrary durations with configurable intermediate cues, and it's covered by unit tests in `shared/src/test/`. What's missing is the watch-side UI to author and save one.

This is the headline item for **V1.1**, along with named presets. If you're contributing and looking for a high-value first task, that UI is it — the hard part is already done and tested. See [Architecture](Architecture) for where the pieces live.

---

## The Sync button

Sync is the feature that makes the timer usable in real conditions rather than merely accurate in the abstract.

### The problem it solves

You start your timer when you see the RC's flag. Between the flag reaching the top of the staff, your brain registering it, and your thumb hitting the screen, somewhere between a few tenths and a couple of seconds have gone by. That error doesn't decay — it rides along for the whole sequence and puts you late (or early) at the line.

### What it does

Tap **Sync** at any point during the countdown and the timer **snaps to the nearest whole minute**. Because you only ever tap it near a signal, "nearest whole minute" resolves to "the minute the RC just signalled," and your accumulated lag disappears.

Practical example: you're 47 seconds into a five-minute sequence, showing 4:13, when the RC makes the four-minute preparatory signal. Tap Sync and the display corrects to 4:00. You've just removed 13 seconds of error.

### Round-to-nearest vs round-down

The default is **round to nearest**, which is the right behaviour when your error could fall either side of the signal.

A **round-down** toggle is available for sailors who prefer to bias conservative — round-down can only ever leave you early to the line, never late. Exposing this as a persistent user setting is a V1.1 item; check the current build for whether it's surfaced in the UI yet.

### When to use it

- Every visible RC signal, as a matter of routine
- Any time you glance at the watch and it disagrees with what the committee boat is doing
- Immediately after recovering the app following a reboot — see [Troubleshooting & FAQ](Troubleshooting-and-FAQ)

### When *not* to use it

Don't Sync in the final ten seconds unless you are genuinely certain of the correction. At that point a mistaken snap costs you more than the drift it fixes.

---

## Related

- [Getting Started](Getting-Started) — installing and running your first sequence
- [Architecture](Architecture) — how cues are modelled and dispatched

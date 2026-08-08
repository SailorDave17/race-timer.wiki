# Architecture

How Race Timer is put together, and why the timing parts are built the way they are.

## Module layout

Two Gradle modules, with a hard dependency direction: `wear` depends on `shared`, never the reverse.

```
race-timer/
├── shared/           # Pure Kotlin — no Android dependency, JVM-testable
│   └── src/
│       ├── main/kotlin/com/racetimer/shared/
│       │   ├── RaceSequence.kt   — cue/sequence models, the six built-in sequences
│       │   ├── TimerEngine.kt    — monotonic engine, sync, state machine, persistence
│       │   ├── LeadIn.kt         — the two-stage signal-box run-up and its id encoding
│       │   ├── CueTiming.kt      — blast/tick/prompt durations, shared by both channels
│       │   ├── CueWaveform.kt    — a cue rendered to PCM
│       │   ├── ScreenPolicy.kt   — keep-awake and max-brightness, per timer state
│       │   ├── RestorePlan.kt    — what a saved race may be restored to, and when
│       │   ├── CountdownFormat.kt— MM:SS and H:MM:SS rendering
│       │   └── BannerLayout.kt   — notice geometry inside a round screen
│       └── test/                 — JVM unit tests, no device required
└── wear/             # Wear OS standalone app
    └── src/main/
        ├── kotlin/com/racetimer/wear/
        │   ├── MainActivity.kt         — Compose UI, service binding, screen policy
        │   ├── TimerService.kt         — foreground service, cue scheduling, feedback
        │   ├── HapticManager.kt        — cue → VibrationEffect waveform
        │   ├── ToneManager.kt          — cue → rendered AudioTrack buffer
        │   ├── SystemMonotonicClock.kt — the engine's clock, on Android
        │   ├── RaceTimerApplication.kt — notification channel creation
        │   └── ui/
        │       ├── Theme.kt
        │       ├── TimerScreen.kt            — countdown face
        │       ├── SequencePickerScreen.kt
        │       ├── CustomDurationScreen.kt   — whole-minute stepper for Custom
        │       ├── LeadInPickerScreen.kt     — box-alert presets
        │       └── LeadInDurationScreen.kt   — dialled box-alert value
        └── res/
```

The split is deliberate and worth preserving. Keeping `shared` free of Android types is what lets the entire timing core be tested on the JVM in milliseconds, with no emulator, no device, and no flaky instrumentation. Any change that would drag a Compose or Android UI dependency into `shared` should be treated as a design smell — push the UI concern up into `wear` instead.

### `shared/` is also where duplicated rules go to be made assertable

Several files in `shared/` are there for a second reason, and it isn't reuse. They are rules that had been written out twice at their call sites and had drifted:

- **`ScreenPolicy.kt`** — keep-awake and max-brightness are *nearly* the same rule, and reading them as accidentally-different is exactly the failure mode. They live in one file so a test can assert the states where they diverge.
- **`RestorePlan.kt`** — the rule for what a saved race may be restored to had previously been written twice in one activity, **inverted**, which is how a preview came to promise something the action wouldn't deliver.
- **`LeadIn.kt`** — `offersLeadIn` reads `countUpAfterFinish` rather than carrying a flag of its own, because a second flag set on precisely the same sequences would be a second copy of one fact.

Both policy functions use an exhaustive `when` with no `else`, so adding a `TimerState` fails the build until someone decides what the screen should do for it.

`shared` is also the seam through which a future phone companion would reuse the engine unchanged.

---

## Timing: the monotonic anchor

Everything hangs off `SystemClock.elapsedRealtimeNanos()`.

The engine does not store "the gun is at 14:32:07." It stores an anchor on the monotonic clock — nanoseconds since boot, a counter that only ever moves forward at a constant rate and continues to advance while the device sleeps. Remaining time is the difference between the anchor and the current reading.

Why this matters on the water:

- **NTP corrections don't move the gun.** If the watch quietly nudges its wall clock by two seconds mid-sequence, a wall-clock timer would jump. The monotonic anchor doesn't notice.
- **Time-zone and DST changes are irrelevant.**
- **Manual clock changes are harmless.**
- **Sleep is counted.** Unlike `uptimeMillis()`, `elapsedRealtime` keeps advancing while the CPU is asleep — exactly what a countdown needs.

The single cost is that the monotonic clock resets to zero on reboot, which is what makes the reboot case a genuinely different recovery path. See [below](#state-persistence-and-recovery).

### Cues are scheduled, not polled

Cues are scheduled against the anchor rather than sampled by the tick loop. That is a measured difference, not a stylistic one: the polling path checked every 50 ms and delivered cue triggers at **±200 ms**; scheduling took the same cues to **±13 ms** on hardware.

The first cue of a race gets one further piece of special handling — it is ticked directly, ahead of persistence, the wake lock, and `startForeground`. Worth knowing why the obvious alternative doesn't work: `handler.post` from inside `onStartCommand` means *"after I return"*, not *"soon"*, because that callback is already on the main Looper.

---

## The state machine

```
IDLE ──start()──> RUNNING ──gun──> FINISHED ──> IDLE          (sailor sequences)
                     │
                     └──gun──> COUNTING_UP ──endRace()──> RACE_ENDED ──> IDLE
                                                                  (race-manager sequences)
```

| State | Meaning |
| --- | --- |
| `IDLE` | No sequence running |
| `RUNNING` | Countdown active — including a [lead-in run-up](#the-lead-in) |
| `PAUSED` | Sequence retained, resumable |
| `FINISHED` | Gun fired, sailor sequence — transient, returns to `IDLE` |
| `COUNTING_UP` | Gun fired, race-manager sequence — elapsed-time race clock, no automatic teardown |
| `RACE_ENDED` | A count-up manually ended; final time frozen for reading |

`countUpAfterFinish` on the sequence is the whole of the fork, and it is deliberately the *only* thing downstream branches on. Lead-in eligibility reads the same flag rather than adding a second one.

### Screen policy

Two pure functions of `TimerState`, in `shared/ScreenPolicy.kt`:

| State | Keep awake | Force max brightness |
| --- | --- | --- |
| `RUNNING` | ✅ | ✅ |
| `RACE_ENDED` | ✅ | ✅ |
| `FINISHED` | ❌ | ✅ |
| `COUNTING_UP` | ❌ | ❌ |
| `IDLE` / `PAUSED` | ❌ | ❌ |

The two rows where they disagree are the substance:

- **`FINISHED`** is transient and comes straight out of `RUNNING`, so the screen is already on and needs no help staying awake — but it is *the gun*, the single worst instant to dim.
- **`COUNTING_UP`** is the inverse. It is unbounded and already allowed to sleep, so forcing an OLED to full brightness for an hour is the battery cost the requirement exists to prevent.

Brightness is a **window** override (`WindowManager.LayoutParams.screenBrightness`), never `Settings.System.SCREEN_BRIGHTNESS`. The system setting is device-wide and needs `WRITE_SETTINGS`, and a crash between its two writes would strand the watch bright — making "restore the previous brightness" a promise the app couldn't keep. A window override has nothing to restore.

---

## Cues: one model, two channels

A cue's audio and its vibration read the same `CueTiming` constants and land on the same blast boundaries, so a cue sounds the shape it feels.

**`SignalPattern`** describes the blast structure — long blasts, short blasts, or a `sustainedMs` held signal that *replaces* the counts rather than following them. **`CueVoice`** is the orthogonal axis: what kind of thing the cue is.

| Voice | On / off | Amplitude | Purpose |
| --- | --- | --- | --- |
| `BLAST` | 500/250 long, 150/150 short | 255 / 200 | A race signal |
| `SYNC` | 60/60 | 110 | A tick counting *into* a signal |
| `PROMPT` | 40/40 | 255 | An instruction to the wearer to act |

The voice exists because `SignalPattern` counts blasts and states durations but has no way to say *"this is a different kind of thing"*. Both channels read it, so a voice that's easy to pick out by ear is equally easy to pick out by feel — which is the whole point on a watch that may be muted or have no speaker at all.

`PROMPT` is the sharpest case: it is a *texture*, not a count. Five 40 ms pulses read as one event, where five short blasts would be 1.5 s of countable pulses — and `3 short` is a real cue at 0:30 of the very sequence a prompt precedes.

### Audio is rendered, not requested

Each cue — every tone and every silence between them — is rendered to PCM by `CueWaveform` and written to a single reused `AudioTrack` in one piece. That mirrors what `HapticManager` always did with `VibrationEffect.createWaveform`.

This replaced a `ToneGenerator.startTone` call per blast, whose duration turned out to be a *cap* rather than a length. Measured on an SM-R925U: 60 ms delivered 80 ms, 150 ms delivered 160 ms, and **500 ms delivered 512 ms five times and 520 ms once in the same race**. Every tone ran past the buzz beside it and ate the silence following it, always in the same direction. Neither cheap fix survived measurement — the CDMA and DTMF families overshoot identically, and a call returning two different lengths from identical arguments cannot be padded.

A sample is a sample, so a rendered buffer has no such freedom. Blast lengths are asserted against `CueTiming` in `CueWaveformTest`, in a module CI runs.

Two further consequences worth knowing before touching this path:

- **One track for the race, not one per cue.** Building a track per cue measured at 89–182 ms of `getOutputForAttr` / `releaseOutput` per cue. The track is created before the race and the buffer written ahead of the deadline; only `play()` waits on a clock.
- **A `MODE_STREAM` track does not start on `play()`.** It waits for a start threshold that defaults to the whole buffer, so an under-filled buffer produces **silence with every API reporting success**.

---

## The lead-in

`LeadIn.kt` models the run-up that lets a race manager start an external signal box on the mark. The sailor-facing explanation is on [Race Manager Mode](Race-Manager-Mode#3-the-signal-box-lead-in); what matters structurally:

**Everything the UI would otherwise branch on lives here as data** — the presets, the custom bounds, the prep constant, the two-stage split, and which sequences offer the control at all. `TimerScreen` asks; it does not decide.

**`sequenceMs` vs `totalMs` is the load-bearing distinction.** A lead-in's ticks fire in the last five seconds of the run-up, so they sit at `sequenceMs + 5 s` *whatever the lead actually is*. Deriving the countdown from the largest cue offset would therefore report a 70-second lead as a 5-second one, silently — and `TimerEngine.start` anchors the gun on exactly that number. So `sequenceMs` reads only cues **not** marked `isLeadIn`, and `totalMs` is declared as `sequenceMs + leadInMs` rather than derived.

**The sequence's own cues pass through untouched, by identity.** The 3-long still fires at 3:00, the tail is bit-for-bit what it was, the gun is the same object. Only the run-up is new. `withLeadIn` arms the *base* sequence, so arming an already-armed one re-arms rather than stacking.

**The run-in reuses `syncRunInto`**, the same generator US Sailing uses into 4:00 and 1:00 — so the run into a lead-in's end and the run into a signal cannot come to mean two different things.

---

## Persistence: the id is the state

`TimerEngine.Snapshot` stores the sequence **id** and the anchor, and `BuiltInSequences.resolve` rebuilds from the id. That makes the id format load-bearing: **anything not derivable from that string cannot survive a process kill.**

Hence two encodings:

| Kind | Id | Carries |
| --- | --- | --- |
| Custom duration | `custom_8m` | 8 whole minutes |
| Armed lead-in | `scholastic_race_manager_alert60s` | the box's 60 s alert window |

Note the lead-in id carries the **box's alert window**, not the total lead — the 70-second run-up is derived by adding the prep constant. The prep stage is deliberately *not* in the id because it isn't a choice; the acknowledged cost is that an id written by one build and restored by another inherits the restoring build's prep.

`resolve` returns **null** rather than falling back to a default. That is the whole point: falling back *was* the bug. `custom_8m` isn't in the built-in list, so a lookup that substitutes on miss reports success while running the wrong duration and the wrong cues. A null forces the caller to decide and to say so on screen — see [`docs/message-surface.md`](https://github.com/SailorDave17/race-timer/blob/develop/docs/message-surface.md). A doubly-armed id is refused for the same reason.

---

## Service and lifecycle

The countdown lives in a **foreground service** (`TimerService`), not in the Activity, which binds to it for display. That's what keeps the sequence alive when the screen goes off or the system decides the Activity is no longer visible. Wear OS's **Ongoing Activity** API surfaces the running countdown in system UI.

The service is declared `specialUse`, with `POST_NOTIFICATIONS`, `WAKE_LOCK`, `VIBRATE`, and both foreground-service permissions in the manifest.

Two constraints to know before changing it:

- **`START_NOT_STICKY` is deliberate.** A sticky restart delivers a null intent and the service dies with `ForegroundServiceDidNotStartInTimeException`.
- **`stopSelf()` does not destroy a service the Activity is still bound to**, so `onDestroy()` and its teardown don't run and the cue cache survives across races. That was measured, and it moved a defect's severity by an order of magnitude once understood.

---

## State persistence and recovery

The running gun time is snapshotted to `SharedPreferences`. There are two distinct recovery paths.

### Process killed, device still up

**Exact recovery.** The monotonic clock hasn't reset, so the stored anchor is still meaningful in the current boot epoch. The engine resumes on precisely the same countdown.

### Device rebooted

**Best-effort recovery.** The monotonic clock has reset, so the anchor no longer refers to anything. The engine reconstructs from wall-clock — subject to exactly the hazards the monotonic design exists to avoid.

So the app restores the timer *and* shows a persistent "Recovered — tap Sync to confirm" line. This is intentional: a recovered-after-reboot timer is a plausible reconstruction awaiting confirmation, not ground truth. **Any change to this path should preserve that distinction.**

Either way the user is offered **Resume** or **Start over** rather than having it decided for them. The rules governing what may be offered live in `RestorePlan.kt`, and one of them is subtle enough to be worth naming: `loadedSequence != null` is **not** "a race exists", because `stop()` keeps the sequence deliberately. Ask `currentState == IDLE` instead — and note `FINISHED` must stay non-IDLE or the screen flips at the gun.

---

## Messages on screen

Three tiers, documented in full in [`docs/message-surface.md`](https://github.com/SailorDave17/race-timer/blob/develop/docs/message-surface.md):

| Tier | Surface | Blocks Start? | Status |
| --- | --- | --- | --- |
| 1 | Transient banner, below the readout | No | Shipped |
| 2 | Blocking notice replacing Start | Yes | Design only — [#13](https://github.com/SailorDave17/race-timer/issues/13) |
| 3 | Persistent status line under the sequence name | No | Shipped |

Two rules govern all of them: **the readout is never covered**, and **the background is not a constant** — it animates through four states, so any message relying on navy disappears exactly when the race gets tense. Use the scrim.

One general lesson is baked into Tier 1's implementation. A self-clearing notice whose timeout starts at the *call* measures wall time, but what was promised is **screen time** — a cold launch on this watch takes 4.4 s to first paint, so the banner's whole life was spent on a screen that didn't exist yet. The dwell now lives in a `LaunchedEffect` in the composable that renders it.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin 1.9.22 |
| Build | Gradle 8.9 / AGP 8.6.1 |
| Watch UI | Jetpack Compose for Wear OS 1.3 |
| Navigation | Wear Compose Navigation |
| Timing | `SystemClock.elapsedRealtimeNanos()` (monotonic) |
| Cue audio | `AudioTrack`, PCM rendered per cue |
| Background | Android `ForegroundService` (`specialUse`) + Wear `OngoingActivity` |
| State | `SharedPreferences` (boot-anchored gun snapshot) |
| Min SDK | 30 (Wear OS 3.5 / Android 11) |
| Compile / Target SDK | 34 |

`compileSdk`/`targetSdk` reached **35** ahead of the 2026-08-31 Wear OS deadline ([#69](https://github.com/SailorDave17/race-timer/issues/69), closed), after the AGP 8.2.2 → 8.6.1 bump it required ([#68](https://github.com/SailorDave17/race-timer/issues/68), closed). Both are done; the deadline is met.

---

## Related

- [Building & Contributing](Building-and-Contributing) — toolchain, Gradle tasks, conventions
- [Race Sequences](Race-Sequences) — the cue model from a user's perspective
- [Race Manager Mode](Race-Manager-Mode) — the count-up clock and the lead-in

# Architecture

How Race Timer is put together, and why the timing parts are built the way they are.

## Module layout

Two Gradle modules, with a hard dependency direction: `wear` depends on `shared`, never the reverse.

```
race-timer/
├── shared/           # Pure Kotlin timer engine — no Android UI dependency
│   └── src/
│       ├── main/kotlin/com/racetimer/shared/
│       │   ├── RaceSequence.kt   — sequence & cue data models, built-in sequences
│       │   └── TimerEngine.kt    — monotonic engine, sync, state persistence
│       └── test/                 — JVM unit tests, no device required
└── wear/             # Wear OS standalone app
    └── src/main/
        ├── kotlin/com/racetimer/wear/
        │   ├── MainActivity.kt         — Compose UI, service binding, screen-on
        │   ├── TimerService.kt         — foreground service, tick loop, cue feedback
        │   ├── HapticManager.kt        — signal → VibrationEffect patterns
        │   ├── ToneManager.kt          — audible alert beep paired with each haptic
        │   ├── RaceTimerApplication.kt — notification channel creation
        │   └── ui/
        │       ├── Theme.kt            — Wear Compose MaterialTheme
        │       ├── TimerScreen.kt      — main countdown face
        │       └── SequencePickerScreen.kt
        └── res/
```

The split is deliberate and worth preserving. Keeping `shared` free of Android UI types is what lets the entire timing core be tested on the JVM in milliseconds, with no emulator, no device, and no flaky instrumentation. Any change that would drag a Compose or Android UI dependency into `shared` should be treated as a design smell — push the UI concern up into `wear` instead.

`shared` is also the seam through which the planned V1.2 phone companion will reuse the engine unchanged.

---

## Timing: the monotonic anchor

Everything hangs off `SystemClock.elapsedRealtimeNanos()`.

The engine does not store "the gun is at 14:32:07." It stores an anchor on the monotonic clock — nanoseconds since boot, a counter that only ever moves forward at a constant rate and continues to advance while the device sleeps. Remaining time is computed as the difference between the anchor and the current monotonic reading.

Why this matters on the water:

- **NTP corrections don't move the gun.** If the watch picks up a signal and quietly nudges its wall clock by two seconds mid-sequence, a wall-clock timer would jump. The monotonic anchor doesn't notice.
- **Time-zone and DST changes are irrelevant.** Sailing across a zone boundary, or racing on the last Sunday in October, has no effect.
- **Manual clock changes are harmless.** The user setting the time doesn't corrupt a live sequence.
- **Sleep is counted.** Unlike `uptimeMillis()`, `elapsedRealtime` keeps advancing while the CPU is asleep, which is exactly the behaviour a countdown needs.

The single cost is that the monotonic clock resets to zero on reboot — which is what makes the reboot case a genuinely different recovery path. See below.

---

## Sync

Sync moves the anchor rather than the display. Given the current elapsed position, the engine computes the nearest whole-minute boundary and shifts the anchor so that position becomes exactly that boundary. Rounding mode is a parameter — nearest by default, with a round-down variant.

Because the correction is applied to the anchor, every downstream consumer — the readout, the colour state, the not-yet-fired cue schedule — corrects together. There is no separate display offset to keep in step.

See [Race Sequences](Race-Sequences) for the sailor-facing explanation of when to press it.

---

## Service and lifecycle

The countdown lives in a **foreground service** (`TimerService`), not in the Activity. The Activity binds to it for display.

This is what keeps the sequence alive when the screen goes off, when the user swipes away to check a Tile, or when the system decides the Activity is no longer visible. Wear OS's **Ongoing Activity** API surfaces the running countdown in the system UI so it's reachable from the watch face.

`MainActivity` holds a **keep-screen-on** flag for the duration of the sequence and releases it the moment the sequence ends — a five-minute display-on window is an acceptable battery cost; an indefinite one is not.

`RaceTimerApplication` creates the notification channel at process start, since a foreground service on modern Android requires one to exist before the service posts its notification.

The service owns the tick loop and dispatches cue feedback through `HapticManager` (signal type → `VibrationEffect` pattern) and `ToneManager` (paired audible beep).

---

## State persistence and recovery

The running gun time is snapshotted to `SharedPreferences`. There are two distinct recovery paths, and the difference between them is the reason the reboot case behaves the way it does.

### Process killed, device still up

**Exact recovery.** The monotonic clock has not reset, so the stored anchor is still meaningful in the current boot epoch. The engine reads it back and resumes on precisely the same countdown it was on. Nothing is lost and nothing needs confirming.

### Device rebooted

**Best-effort recovery.** The monotonic clock has reset to zero, so the stored anchor no longer refers to anything. The engine falls back to reconstructing the sequence from wall-clock time — which is subject to exactly the NTP and clock-change hazards the monotonic design exists to avoid.

The app therefore restores the timer *and prompts you to tap Sync* to confirm it against the flag. This is intentional: a recovered-after-reboot timer is presented as a plausible reconstruction awaiting confirmation, not as ground truth. Any change to this path should preserve that distinction rather than quietly presenting reconstructed state as authoritative.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin 1.9 |
| Build | Gradle 8.4 / AGP 8.2 |
| Watch UI | Jetpack Compose for Wear OS 1.3 |
| Navigation | Wear Compose Navigation |
| Timing | `SystemClock.elapsedRealtime()` (monotonic) |
| Background | Android `ForegroundService` + Wear `OngoingActivity` |
| State | `SharedPreferences` (boot-anchored gun snapshot) |
| Min SDK | 30 (Wear OS 3.5 / Android 11) |
| Target SDK | 34 |

---

## Related

- [Building & Contributing](Building-and-Contributing) — toolchain and Gradle tasks
- [Race Sequences](Race-Sequences) — the cue model from a user's perspective

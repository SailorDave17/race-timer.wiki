# Getting Started

This page is for sailors and race managers. If you want to build the app from source, see [Building & Contributing](Building-and-Contributing) instead.

## What you need

- A Wear OS watch running **Wear OS 3.5 or newer** (Android 11 / API 30 and up)
- The Race Timer APK, or a build installed from source

Race Timer runs entirely on the watch. Once installed you can leave your phone in the dry bag — no pairing, no Bluetooth link, no cell signal needed.

## Installing

Race Timer's watch app is on Google Play's **internal testing** track ([#79](https://github.com/SailorDave17/race-timer/issues/79), shipped 2026-08-13). That track is invitation-only, so if the owner has
added your Google account you can install it from Play like any other app — and that is the
build worth trusting on the water, because it is signed and R8-processed exactly as a released
one is. Open release is not done; it needs [#80](https://github.com/SailorDave17/race-timer/issues/80).

Without an invitation, install a debug build over ADB:

```bash
# with the watch connected over USB or ADB-over-Wi-Fi
./gradlew :wear:installDebug
```

If you were handed an APK file rather than the source:

```bash
adb install race-timer.apk
```

Enabling ADB on a Wear OS watch: **Settings → System → About → Build number**, tap seven times to unlock Developer options, then **Settings → Developer options → ADB debugging**. For a wireless connection, also enable **Wireless debugging**.

> On some Samsung / One UI watches, Build number lives under **Settings → About watch → Software info → Software version** instead. The full pairing procedure, including the pair-port trap that costs everyone an hour, is in [`docs/watch-setup.md`](https://github.com/SailorDave17/race-timer/blob/develop/docs/watch-setup.md).

## Before you go afloat

Two checks worth making habitual, in this order:

1. **Vibrate mode is fine.** It used to silence the app's cues completely on some watches, which was not obvious until the start you needed the sound for. [#95](https://github.com/SailorDave17/race-timer/issues/95) fixed that: cues are now played on a channel vibrate mode does not mute, so you no longer have to remember this before a race. Two cases can still leave you on haptics alone — Do Not Disturb where the app has not been granted notification-policy access, and outright audio-hardware failure — and the app warns you about both ([#96](https://github.com/SailorDave17/race-timer/issues/96)).
2. **Check the battery.** A foreground service with the screen held on for a full sequence is not free, and a dead watch at the warning signal helps nobody.

## Your first sequence

1. **Open the app.** You land on the countdown face.
2. **Pick your sequence.** Tap the sequence name at the top to open the picker. There are five built-ins plus **Custom…** — see [Race Sequences](Race-Sequences) for what each one does. If you're running the start rather than sailing it, pick one of the two **Race Manager** modes and read [Race Manager Mode](Race-Manager-Mode) first.
3. **Start on the warning signal.** Tap **Start** the instant the RC raises the warning flag — the flag, not the horn. The horn is only for attention; the flag is what counts.
4. **Listen for the ticks.** On the US Sailing sequences you get five quick, light ticks running into the 4:00 and 1:00 signals. They're your cue to have a thumb ready.
5. **Sync as you go.** Every time the RC makes a signal you can see, tap **Sync**. The timer snaps to a whole minute — up to the minute just signalled if you are within ten seconds of it, down to the minute below otherwise — absorbing whatever lag crept in between the flag going up and your thumb landing.
6. **Sail the start.** The watch buzzes each cue, the background runs amber then red, and at zero you get a sustained blast and a green screen.

## Reading the screen

The countdown face is a single large **MM:SS** readout, sized to be legible through spray and driven to maximum panel brightness while a race is on screen in ordinary light — in bright sun (above ~3,000 lux) the override is released so automatic brightness can reach the panel's sunlight range, which the forced maximum cannot ([#12](https://github.com/SailorDave17/race-timer/issues/12)). The background colour carries the state:

| Colour | Meaning |
| --- | --- |
| Navy | Normal countdown |
| Amber | Final minute |
| Flashing red | Final ten seconds |
| Green | The gun |

The buttons under the readout change with what's happening:

| You'll see | When |
| --- | --- |
| **Start** | Idle, ready to go |
| **Start** + **Lead-in** | Idle, on a race-manager sequence ([what Lead-in does](Race-Manager-Mode#3-the-signal-box-lead-in)) |
| **Resume** + **Start over** | The app was killed with a race in progress and found it again |
| **Stop** alone | During a lead-in run-up — [Sync is deliberately unavailable](Race-Manager-Mode#sync-is-unavailable-during-a-lead-in) |
| **Sync** + **Stop** | Countdown running |
| **End Race** | A race-manager count-up is running |
| **Done** | A race-manager race has ended, final time frozen |

They're sized for cold, wet, gloved thumbs rather than for elegance.

## Feeling the signals

Haptic patterns mirror the sound signals a Race Committee makes, so you can keep your eyes on the boat. Every cue's vibration and its tone land on the same blast boundaries — a cue feels the shape it sounds.

| Pattern | Means |
| --- | --- |
| Long buzz (500 ms) | One long horn blast |
| Quick tap (150 ms) | One short horn blast |
| Sustained buzz (3 s) | The gun |
| Five fast light ticks | Counting *into* a signal — not a signal itself |
| A 400 ms stutter | **Press the signal box now** (race-manager lead-in only) |

The three lightest and shortest cues are the ticks, on purpose: brevity and reduced strength are what stop a tick ever being mistaken for a signal, and that difference has to survive with the speaker off.

Each cue is paired with an audible tone, but on a noisy, windy start line **expect to feel the timer rather than hear it**. Treat the tone as a bonus.

## Habits worth building

- **Sync on every visible signal**, not just when something feels wrong. It costs nothing, and each sync re-zeroes your accumulated error.
- **Start the timer on the flag going up.** Under RRS 26 the visual signal governs; the sound is a courtesy.
- **Do a dry run on shore** before your first race so the buzz patterns are familiar and you aren't decoding them at 1:30 in traffic. If you're running a lead-in, do that dry run *with the box*.
- **Don't Sync inside the last ten seconds** unless you're certain. A mistaken snap there costs more than the drift it fixes.

## If something goes wrong

The app is built so the failures that matter are recoverable. A killed process comes back **exactly** — the same countdown, the same gun. After a full device reboot it recovers best-effort and asks you to tap Sync to confirm against the flag, because a reconstruction should never present itself as ground truth.

See [Troubleshooting & FAQ](Troubleshooting-and-FAQ) for what to do about silent cues, a screen that went to sleep, or a watch that rebooted mid-sequence.

## Next

- [Race Sequences](Race-Sequences) — full signal tables and the Sync button in detail
- [Race Manager Mode](Race-Manager-Mode) — if you're running the start rather than sailing it
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — when something goes sideways on the water

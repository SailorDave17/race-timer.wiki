# Getting Started

This page is for sailors. If you want to build the app from source, see [Building & Contributing](Building-and-Contributing) instead.

## What you need

- A Wear OS watch running **Wear OS 3.5 or newer** (Android 11 / API 30 and up)
- The Race Timer APK, or a build installed from source

Race Timer runs entirely on the watch. Once installed you can leave your phone in the dry bag — no pairing, no Bluetooth link, no cell signal needed.

## Installing

Race Timer is not yet on the Play Store. Until then, install a debug build over ADB:

```bash
# with the watch connected over USB or ADB-over-WiFi
./gradlew :wear:installDebug
```

If you were handed an APK file rather than the source:

```bash
adb install race-timer.apk
```

Enabling ADB on a Wear OS watch: **Settings → System → About → Build number**, tap seven times to unlock Developer options, then **Settings → Developer options → ADB debugging**. For a wireless connection, also enable **Debug over Wi-Fi** and note the IP address it shows.

## Your first sequence

1. **Open the app.** You'll land on the countdown face.
2. **Pick your sequence.** Swipe to the sequence picker and choose US Sailing, Scholastic, or Club. See [Race Sequences](Race-Sequences) for what each one does.
3. **Start on the warning signal.** Tap start the instant the RC raises the warning flag — the flag, not the horn. The horn is only for attention; the flag is what counts.
4. **Sync as you go.** Every time the RC makes a signal you can see, tap **Sync**. The timer snaps to the nearest whole minute, absorbing whatever lag crept in between the flag going up and your thumb landing.
5. **Sail the start.** The watch buzzes each cue and flashes on the final ten seconds. At zero you get the gun pattern and a green screen.
6. **Stop** when you're across the line. The screen-on lock releases automatically when the sequence ends.

## Reading the screen

The countdown face is a single large **MM:SS** readout, sized to be legible in direct sun and through spray. The background colour carries the state:

| Colour | Meaning |
| --- | --- |
| Navy | Normal countdown |
| Amber | Final minute |
| Flashing red | Final ten seconds |
| Green | The gun — sequence has started |

Two large buttons sit under the readout: **Sync** and **Stop**. They're sized for cold, wet, gloved thumbs rather than for elegance.

## Feeling the signals

Haptic patterns mirror the sound signals a Race Committee makes, so you can keep your eyes on the boat:

| Pattern | Corresponds to |
| --- | --- |
| Long buzz | One long horn blast |
| Quick tap | One short horn blast |
| Triple buzz | The start signal (the gun) |

Each haptic is paired with an audible beep. On a noisy, windy start line you should expect to feel the timer rather than hear it — treat the tone as a bonus, not the signal.

## Habits worth building

- **Sync on every visible signal**, not just when something feels wrong. It costs nothing and each sync re-zeroes your accumulated error.
- **Start the timer on the flag going up.** Under RRS 26 the visual signal governs; the sound is a courtesy.
- **Do a dry run on shore** before your first race so the buzz patterns are familiar and you aren't decoding them at 1:30 in traffic.
- **Check the watch battery before launching.** A foreground service with the screen held on for a full sequence is not free, and a dead watch at the warning signal helps nobody.

## Next

- [Race Sequences](Race-Sequences) — full signal tables and the Sync button in detail
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — when something goes sideways on the water

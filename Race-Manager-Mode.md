# Race Manager Mode

Race Timer runs both sides of the start line. This page is the committee side: what the two race-manager sequences do differently, why the clock keeps running after the gun, and how to start the watch in step with an external signal box.

Signal tables for both sequences are on [Race Sequences](Race-Sequences#us-sailing--race-manager).

| Sequence | Length | Based on |
| --- | --- | --- |
| **US Sailing — Race Manager** | 5:00 | RRS 26 |
| **Scholastic — Race Manager** | 3:00 | ICSA / RRS Appendix S |

Three things make these different from a sailor's countdown, and all three follow from one fact: **you are the thing being counted down to.**

---

## 1. Re-voiced for sounding, not counting

A sailor's sequence is voiced for reading off the wrist: the marks that move a flag are **doubled** so they can be told apart from the ones that merely report the time, and it keeps cross-check ticks a committee has no use for. On US Sailing that means long blasts above the minute and short ones below it, with 5:00, 4:00 and 1:00 doubled.

A race manager has the opposite problem. You are *making* the sounds, so the wrist should match what your horn is doing rather than be re-voiced for reading:

- **One long at the marks the horn sounds.** US Sailing — Race Manager gives 1 long at 5:00, 4:00 and 1:00, where the sailor version doubles all three to 2 long. The **count** is what separates them, not the blast length — until [#117](https://github.com/SailorDave17/race-timer/issues/117) the sailor side sounded 1 short, 2 short and 2 short, and the length separated them too.
- **Silence at the cross-check marks.** No 3:00 or 2:00 on US Sailing; no 0:50 or 0:40 on Scholastic. Those exist for a sailor checking their watch against you — and you are the reference, so there is nothing to check against.
- **No doubled final five** on Scholastic — Race Manager. The doubled pulse is a phase-change signal for a sailor counting down on the line. You are running your own countdown by ear.

The RRS 26 schedule was confirmed against the **iStart Owner's Manual v2.0**, whose Rule 26 loud-horn table is 1 long at each of those three marks and nothing at the two silent ones.

### The sync run into the gun

US Sailing — Race Manager replaces the whole final minute with a third five-tick sync run, into 0:00. All three run-ins then become the same device: you learn one cadence and it means the same thing every time.

That matters most at the gun. The run-in stays categorically distinct from the signals themselves — it is on the [sync voice](Race-Sequences#reading-the-tables), shorter and weaker than any blast — which is precisely what stops the count being mistaken for the signal at the one mark that must never be anticipated.

---

## 2. The gun is not the end — the race clock is

For a sailor the gun is the finish of the app's job. For a committee it is the moment race duration starts mattering.

So race-manager sequences **do not reset at 0:00**. The gun fires, and the same clock keeps running as an elapsed-time race clock, counting up from the gun:

| | Sailor sequences | Race-manager sequences |
| --- | --- | --- |
| At 0:00 | Green gun screen, then back to idle | Green gun, then **counts up** |
| Display | `MM:SS` | `MM:SS`, extending to `H:MM:SS` |
| Ends when | Automatically | You tap **End Race** |
| Then | Idle | Final time **frozen on screen** until you tap Done |

**End Race** freezes the final elapsed time rather than snapping straight back to idle — you almost always want to read it, and a clock that clears itself the instant you stop it is useless for that.

### The screen is allowed to sleep during a count-up

Everywhere else in the app the screen is held awake for the whole countdown. The count-up is the exception, and deliberately: it has no bound. An hour of racing is ordinary, and holding an OLED panel awake at full brightness for an hour is a real battery cost with nothing to show for it.

The foreground service keeps timing regardless. Wake the watch whenever you want the number; it will be right.

This is one of exactly two places where the "hold the screen awake" and "drive the panel bright" rules disagree — they're written as a single table in `shared/ScreenPolicy.kt` so a test can assert the divergence rather than leaving it to be rediscovered. See [Architecture](Architecture#screen-policy).

---

## 3. The signal-box lead-in

On the committee boat the watch is not the only thing making noise. **The fleet hears the box; you hear your wrist.** If the two aren't started together, whatever gap your thumb introduces is a gap the fleet races to for the entire sequence.

No mid-run Sync can fix it. Sync snaps a *drifted* watch onto a sequence already under way — aligning two devices at the instant they both begin is a different problem.

So the watch waits for you. But it waits in **two stages**, because a signal box does not begin its sequence when you press it.

### Why two stages

The iStart Pro's ALERT — an optional 5 short horns before the first warning signal — sits at the **top** of the box's programme. Pressing START sounds the alert *immediately*, and the box's real first signal comes one alert-window later. From the Owner's Manual v2.0:

| Box mode | Alert at | First signal at | Window |
| --- | --- | --- | --- |
| Dinghy (RRS App. S, 3 min) | 3:15 | 3:00 | **15 s** |
| Rule 26 (5 min) | 6:00 | 5:00 | **60 s** |
| Alert switched off | — | — | **0 s** |

So you must press the box one alert-window *before* the watch's own first signal — and how far before depends on how the box is configured. A single fixed run-up would be wrong at every setting but one.

*(That Dinghy schedule is cue-for-cue identical to Scholastic — Race Manager, arrived at independently. Which is what makes these numbers this app's rather than a vendor's trivia.)*

### What it looks like

Arming a 60-second box on a 3:00 sequence gives a 4:10 clock:

```
4:10  tap Start
  |   STAGE 1 — PREP: 10 seconds to get a hand to the box
4:05  |   last five seconds tick, on the sync voice
4:00  PRESS THE BOX  ← prompt cue: a 400 ms stutter, unmistakable
  |   STAGE 2 — the box's ALERT WINDOW.
  |   The box sounds its 5 short horns here. The watch is silent —
  |   the box is doing the talking.
3:00  the sequence's own first signal (3 long), and confirmation
  |   that the two devices agree
  |   ...the sequence exactly as it always was...
0:00  gun, then the race clock counts up
```

**Prep is a fixed 10 seconds.** It is the time to move a hand, which doesn't vary from club to club the way a box's configuration does — and every value a picker offers is one more thing to get wrong on the water.

### Setting it

The **Lead-in** button sits next to Start, and **only on race-manager sequences**. A sailor has no box to sync to, and a sailor who triggers this by accident starts their race late — the one error this app must never introduce.

You are asked for the **box's alert window**, not the total lead. That's deliberate: the alert setting is a fact you already hold — it's printed on the mode chart on the back of your unit — whereas a total is something you'd have to compute from it. The screen shows you both before you commit.

| Choice | Total run-up |
| --- | --- |
| **None** — box sounds no alert | 10 s |
| **15 s** — iStart Dinghy | 25 s |
| **60 s** — iStart Rule 26 | 70 s |
| **Custom** — dial any value from 5 s to 2:00 | 10 s + your value |

All three presets are offered whatever sequence is loaded. Which alert pairs with which racing style is your business, your box may be set to something the watch cannot infer, and guessing is how two devices end up disagreeing.

With the alert set to **none**, the press moment and the sequence's own first signal are the same instant, so the prompt is dropped — the 3-long is already unmissable and already means "the box should be going now."

### The press prompt is a texture, not a count

The cue at the press moment is its own voice: **five 40 ms pulses at full strength**, 400 ms of stutter that reads as *one event*.

That's not a stylistic choice. The prompt fires 15 or 60 seconds before a `3 long` — and `3 short` is a real cue at 0:30 of the very same sequence. A prompt you could *count* invites being read as a blast pattern, and a race manager who reads an instruction as a signal has misread the most important cue in the lead-in.

It's the strongest vibration the app produces, for the opposite reason sync ticks are the weakest: it is the one cue you must *act* on, your eyes are on the box rather than the watch, and the speaker may be muted.

### Sync is unavailable during a lead-in

The Sync button is **removed** — not greyed out — for the duration of the run-up, and Stop takes the full width on its own.

There is nothing to snap to yet: the sequence proper hasn't begun. Worse, snapping 4:07 to 4:00 on a 3:00 sequence would silently delete seven seconds of the very run-up the lead-in exists to protect. The button is removed rather than disabled because a control that takes the tap and does nothing reads as broken.

### It survives a process kill

The box-alert setting lives *inside* the sequence id — `scholastic_race_manager_alert60s` — for the same reason a Custom duration does. The id is the whole of what persistence stores about your choice, so anything not derivable from that string could not come back.

Kill the app mid-run-up and it returns on the right clock, in the right stage, at whatever alert value you armed.

One honest caveat: the **prep** stage is *not* in the id, because it isn't a choice. An id written by one build and restored by a later one with a different prep constant would inherit the restoring build's prep. Ten seconds either way on a race already under way is a smaller error than carrying a constant in every id to guard against a change nobody is planning.

---

## Before you run a race on it

- **Vibrate mode no longer matters.** It used to silence the app's cues entirely on some watches, and was the single most likely way a start went wrong; [#95](https://github.com/SailorDave17/race-timer/issues/95) made the cues audible regardless. If a start is silent now, it is Do Not Disturb without notification-policy access, or the audio hardware — the app warns on both. See [Troubleshooting](Troubleshooting-and-FAQ#the-cues-are-completely-silent).
- **Do one full dry run with the box** before the first sequence of the day, at the alert setting you'll actually use. The lead-in is the one feature where the watch and a second device have to agree, and shore is a much better place to find out they don't.
- **The visual signal governs.** Under RRS 26 the flag is the signal and the sound is for attention. The watch is an aid to your timing, not a substitute for your own procedure.

---

## Related

- [Race Sequences](Race-Sequences#us-sailing--race-manager) — the cue-by-cue signal tables
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — silent cues, screen sleep, recovery
- [Architecture](Architecture#the-lead-in) — how the two stages are modelled

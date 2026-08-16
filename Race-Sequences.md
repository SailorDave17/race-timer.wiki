# Race Sequences

Race Timer ships with **five built-in sequences and a Custom one**, in two families: three voiced for a sailor counting down to the gun, two voiced for a race committee sounding the signals, plus Custom at any whole number of minutes.

A sequence is a duration plus an ordered list of **cues** — points in the countdown where the app fires a haptic pattern, a tone, and a colour change. Sequences are defined in [`shared/src/main/kotlin/com/racetimer/shared/RaceSequence.kt`](https://github.com/SailorDave17/race-timer/blob/develop/shared/src/main/kotlin/com/racetimer/shared/RaceSequence.kt); **that file is authoritative if anything here disagrees with the app.**

| Sequence | Length | For | After the gun |
| --- | --- | --- | --- |
| [US Sailing 5-4-1-Go](#us-sailing-5-4-1-go-rrs-26) | 5:00 | Sailor | Resets |
| [US Sailing — Race Manager](#us-sailing--race-manager) | 5:00 | Committee | Counts up |
| [Scholastic (ICSA)](#scholastic--icsa-3-minute) | 3:00 | Sailor | Resets |
| [Scholastic — Race Manager](#scholastic--race-manager) | 3:00 | Committee | Counts up |
| [Club 3-2-1-Go](#club-3-2-1-go) | 3:00 | Sailor | Resets |
| [Custom](#custom) | Any whole minutes, min 1:00 | Sailor | Resets |

The two race-manager sequences have [their own page](Race-Manager-Mode) — this one gives their signal tables, that one explains the count-up clock and the signal-box lead-in.

---

## Reading the tables

Each cue is described by its **blast pattern** and its **voice**. The pattern is what you feel and hear; the voice is what kind of thing it is.

| Voice | What it means | Feel |
| --- | --- | --- |
| **Blast** | A race signal — what the committee is sounding | 500 ms long / 150 ms short blasts, full strength |
| **Sync tick** | A wrist-only tick counting *into* a signal, so you can catch a drifted watch before the mark rather than after it | 60 ms, reduced strength — deliberately unlike a signal |
| **Prompt** | An instruction to *you*, to act now. Only used by the [lead-in](Race-Manager-Mode#3-the-signal-box-lead-in) | 5 × 40 ms stutter at full strength — one event, not a count |

Sync ticks are never signals and must never be mistaken for them. That is why they are shorter *and* weaker: on a muted watch, amplitude alone carries the difference.

---

## The shared final minute

Three sequences — US Sailing, Scholastic, and Custom — end with exactly the same final minute. It is factored out in the source for that reason, so the last minute cannot come to mean two different things depending on which sequence is loaded.

| Time to start | Pattern |
| --- | --- |
| 0:50 | 1 short |
| 0:40 | 1 short |
| 0:30 | 3 short |
| 0:20 | 2 short |
| 0:10, 0:09, 0:08, 0:07, 0:06 | 1 short each |
| 0:05, 0:04, 0:03, 0:02, 0:01 | **2 short each** |
| 0:00 | Sustained 3-second blast — **the gun** |

The last ten seconds are **two phases, not one**. From 0:10 to 0:06 the ticks are flat and single; from 0:05 to 0:01 they double. Within each phase every second is identical, so you count pulses rather than decode a pattern — the single change of shape between them is the whole message, and it is why 0:10 to 0:06 must stay single.

**The doubled final five is shared by every sequence in the app**, Club and Custom included, so you never have to remember which one is loaded to know what the last five seconds mean.

---

## US Sailing 5-4-1-Go (RRS 26)

The standard five-minute sequence under Racing Rules of Sailing rule 26 — what you'll see at most club, one-design, and handicap regattas in the United States.

| Time to start | Pattern | Voice | Signal |
| --- | --- | --- | --- |
| 5:00 | **2 long** | Blast | Warning — class flag up |
| 4:05 → 4:01 | 1 tick per second | Sync | Counting into the prep signal |
| 4:00 | **2 long** | Blast | Preparatory — P/I/Z/U flag up |
| 3:00 | 1 long | Blast | 3 minutes |
| 2:00 | 1 long | Blast | 2 minutes |
| 1:05 → 1:01 | 1 tick per second | Sync | Counting into the one-minute signal |
| 1:00 | **2 long** | Blast | One-minute — prep flag down |
| 0:50 → 0:01 | *(the shared final minute above)* | Blast | |
| 0:00 | Sustained 3 s | Blast | **Start** |

**Long above the minute, short below it.** That is the whole grammar: a long blast is a signal the committee is sounding, a short one is the wrist counting, and a sync tick is neither. The three marks that move a flag — warning at 5:00, prep up at 4:00, prep down at 1:00 — are **doubled**, so they stand apart from the plain minute reminders at 3:00 and 2:00 that only tell you the time. The shared final minute below 1:00 stays short throughout: down there you are counting, not being signalled.

RRS 26 sounds one signal at each mark, so the doubling is a re-voicing for the wrist rather than a transcription of the rule.

**This changed in [#117](https://github.com/SailorDave17/race-timer/issues/117).** The sequence was short blasts throughout until then, on the reasoning that a sailor cannot count one 500 ms buzz against another without looking. Sailing it settled that the other way: the minute signals sounded too short on the water, and 5:00 sounding like a plain minute tick rather than the warning signal was part of why.

The committee-side version sounds **1 long** at its three signals — matching the iStart manual's Rule 26 horn schedule, because a race manager is sounding the signals rather than reading them off the wrist. See [US Sailing — Race Manager](#us-sailing--race-manager).

Notes for the rail:

- The **preparatory flag** tells you which start penalties are in force. P is a plain individual recall; I, Z, U, and black each escalate what happens if you're over early. The timer doesn't know which flag is flying — that's on you to read.
- Under RRS 26 a sequence may be started for a later class while an earlier class is still racing. Race Timer counts one sequence at a time; chained and rolling starts are on the roadmap, not shipped.

---

## US Sailing — Race Manager

The committee side of the sequence above. Full explanation on the [Race Manager Mode](Race-Manager-Mode) page; the signal table is here.

| Time to start | Pattern | Voice | Signal |
| --- | --- | --- | --- |
| 5:00 | **1 long** | Blast | Warning — class flag up |
| 4:05 → 4:01 | 1 tick per second | Sync | Counting into the prep signal |
| 4:00 | **1 long** | Blast | Preparatory — P/I/Z/U flag up |
| 3:00 | *silent* | | |
| 2:00 | *silent* | | |
| 1:05 → 1:01 | 1 tick per second | Sync | Counting into the one-minute signal |
| 1:00 | **1 long** | Blast | One-minute — prep flag down |
| 0:05 → 0:01 | 1 tick per second | Sync | **Counting into the gun** |
| 0:00 | Sustained 3 s | Blast | **Start** — then the clock counts up |

Three deliberate departures from the sailor sequence:

- **1 long at 5:00, 4:00 and 1:00.** You are sounding the signals, not counting them, so the long matches what your own horn is doing. Confirmed against the iStart Owner's Manual v2.0, whose Rule 26 loud-horn schedule is 1 long at each of those three marks.
- **Silent at 3:00 and 2:00.** Those are cross-check marks for a *sailor*, and the committee is the thing being cross-checked against. The manual's table has no entries there either.
- **A third sync run, into the gun**, replacing the shared final minute entirely. All three run-ins become the same device, so you learn one cadence and it means the same thing every time — and it keeps the run-in categorically distinct from the signals, which matters most at the gun, the one mark that must not be anticipated by mistake.

---

## Scholastic / ICSA (3-minute)

The three-minute sequence used in college and high-school sailing. It's dense — the signals come thick — which is exactly why having them on your wrist helps.

| Time to start | Pattern | Voice | Signal |
| --- | --- | --- | --- |
| 3:00 | 3 long | Blast | Warning |
| 2:00 | 2 long | Blast | Preparatory |
| 1:30 | 1 long + 3 short | Blast | |
| 1:00 | 1 long | Blast | One-minute |
| 0:50 → 0:01 | *(the shared final minute above)* | Blast | |
| 0:00 | Sustained 3 s | Blast | **Start** |

The 3:00-to-1:00 opening is the ICSA blast pattern the Race Committee actually sounds, and it is shared bit-for-bit with the race-manager variant — the two differ only below the minute.

---

## Scholastic — Race Manager

Same 3:00-to-1:00 opening, its own cadence below the minute. Full explanation on the [Race Manager Mode](Race-Manager-Mode) page.

| Time to start | Pattern | Voice | Signal |
| --- | --- | --- | --- |
| 3:00 | 3 long | Blast | Warning |
| 2:00 | 2 long | Blast | Preparatory |
| 1:30 | 1 long + 3 short | Blast | |
| 1:00 | 1 long | Blast | One-minute |
| 0:30 | 3 short | Blast | |
| 0:20 | 2 short | Blast | |
| 0:10 | 1 short | Blast | |
| 0:05, 0:04, 0:03, 0:02, 0:01 | **1 short each** | Blast | Single, *not* doubled |
| 0:00 | Sustained 3 s | Blast | **Start** — then the clock counts up |

Compared with the sailor version: no 0:50 or 0:40 warning ticks, nothing between 0:09 and 0:06, and the final five are **single** rather than doubled. A race manager is tracking their own countdown by ear rather than cross-checking a watch against a committee, so the doubled-pulse phase-change signal that the sailor cadence exists for doesn't apply.

---

## Club 3-2-1-Go

A stripped-down three-minute sequence for casual club racing, beer-can series, and practice starts. No preparatory-flag semantics, no penalty flags — just a countdown everyone can follow.

| Time to start | Pattern | Voice | Signal |
| --- | --- | --- | --- |
| 3:00 | 1 long | Blast | Warning |
| 2:00 | 1 long | Blast | Preparatory |
| 1:00 | 1 long | Blast | One-minute |
| 0:05, 0:04, 0:03, 0:02, 0:01 | 2 short each | Blast | The shared doubled final five |
| 0:00 | 1 long + 3 short | Blast | **Start** |

Club carries the doubled final five and **nothing else below the minute** — it has never had a final-minute cadence, and giving it one would be a re-voicing of its own. The last five seconds are the exception because they must mean the same thing in every sequence.

Note the gun here is `1 long + 3 short` rather than the sustained blast the other sequences use.

---

## Custom

Any whole number of minutes, minimum 1:00, no maximum. Choose **Custom…** in the sequence picker and set the duration on the stepper.

| Time to start | Pattern |
| --- | --- |
| Every whole minute, from the top down to and including 1:00 | 1 long |
| 0:50 → 0:01 | *(the shared final minute above)* |
| 0:00 | Sustained 3 s — **the gun** |

Nothing here is a new voice. The minute cue is the same `1 long` that Scholastic sounds at 1:00, and everything below the minute is the Scholastic tail bit-for-bit — so an unfamiliar duration still ends in a countdown you already race to. Only the length above the minute is yours.

A 1-minute race is therefore one long blast at 1:00, the tail, and the gun. That's the minimum, and it's *why* the minimum is 1:00 rather than shorter: below a minute there is no minute cue left to sound and the tail itself would be truncated.

**How it survives a process kill.** The duration lives *inside* the sequence id — a 12-minute race is `custom_12m` — because the id is the only thing persistence stores about your choice. Anything not derivable from that string could not come back after the app is killed. The same trick carries the [lead-in's](Race-Manager-Mode#3-the-signal-box-lead-in) box-alert setting.

---

## The Sync button

Sync is the feature that makes the timer usable in real conditions rather than merely accurate in the abstract.

### The problem it solves

You start your timer when you see the RC's flag. Between the flag reaching the top of the staff, your brain registering it, and your thumb hitting the screen, somewhere between a few tenths and a couple of seconds have gone by. That error doesn't decay — it rides along for the whole sequence and puts you late (or early) at the line.

### What it does

Tap **Sync** at any point during the countdown and the timer **snaps to a whole minute**. Which minute is decided on the assumption you tapped on the signal — on it, or a fraction late, but never before it. If the display is within ten seconds of a whole minute it rounds **up** to that minute; any further and the watch is taken to be carrying time the sequence has already spent, so it snaps **down** to the minute below. Either way your accumulated lag disappears.

Practical example: you're 47 seconds into a five-minute sequence, showing 4:13, when the RC makes the four-minute preparatory signal. Tap Sync and the display corrects to 4:00. You've just removed 13 seconds of error.

And the other way: if your watch had run slightly fast and showed 3:55 at that same signal, Sync **adds** five seconds and puts you back on 4:00. That is the ten-second window at work — it is there for the gap between the flag and your thumb, which is the only reason a correct watch ever reads below the mark.

Sync moves the **anchor**, not the display — so the readout, the colour state, and every cue that hasn't fired yet all correct together. There's no separate display offset that could fall out of step.

### The sync ticks are there to help you use it

The five ticks running into 4:00 and 1:00 on the US Sailing sequences exist for exactly this. They give you a beat of warning *before* the mark, which is the only moment drift can still be corrected — the mark itself is already too late.

### Why it isn't round-to-nearest

Until [#150](https://github.com/SailorDave17/race-timer/issues/150) the snap went to whichever minute was closer. That quietly assumed you might have tapped up to half a minute *before* the signal — which nobody does, because you cannot tap a flag you have not seen yet. It also could not correct an error larger than thirty seconds at all.

The rule above replaces both halves: ten seconds of upward correction for the lag between the flag and your thumb, and flooring for everything else. There is no round-down toggle and no longer anything for one to do.

The one thing Sync cannot rescue is a watch running more than ten seconds **ahead** of the sequence. Nothing in a single tap tells that apart from a watch running fifty seconds behind, and only one of those two actually happens.

### When *not* to use it

- **In the final ten seconds**, unless you're genuinely certain of the correction. At that point a mistaken snap costs more than the drift it fixes.
- **During a lead-in.** You can't — the button is removed, on purpose. See [Race Manager Mode](Race-Manager-Mode#sync-is-unavailable-during-a-lead-in).

---

## Related

- [Race Manager Mode](Race-Manager-Mode) — the count-up clock and the signal-box lead-in
- [Getting Started](Getting-Started) — installing and running your first sequence
- [Architecture](Architecture) — how cues are modelled, scheduled, and dispatched

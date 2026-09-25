# Troubleshooting & FAQ

On-water problems first, then build and deploy problems, then the known open defects.

> **Read this before your first race:** [the cues are completely silent](#the-cues-are-completely-silent) is still the most likely way a start goes wrong. Vibrate mode no longer causes it — Do Not Disturb does, and it is a one-tap fix once you know.

---

## On the water

### The cues are completely silent

**Check Do Not Disturb.** As of [#95](https://github.com/SailorDave17/race-timer/issues/95), shipped 2026-08-06, that is the only case left.

Vibrate mode used to silence the app completely — on the Samsung Galaxy Watch 5 Pro (`SM-R925U`) the alarm audio stream is aliased to the notification stream, which vibrate mode mutes — while the haptics kept firing normally, so nothing looked wrong. The app now picks a stream the ringer has not muted, raises that stream for the duration of the race, and puts it back afterwards. A watch on vibrate **with the media slider at zero** now sounds every cue: measured on hardware, fourteen cues delivered, gun at 3000 ms exactly. There is no setting that can turn this off, deliberately.

**Do Not Disturb is the exception.** Under DND the system refuses the volume change *silently* — it does not error, it simply does not happen — so the race runs with the cues inaudible. Turn DND off before a start. The app deliberately does not take the permission that would let it override DND, because DND is something you switch on on purpose, unlike vibrate, which is usually left on by accident.

The app now warns you before the start when it knows it could not make the cues audible ([#96](https://github.com/SailorDave17/race-timer/issues/96), shipped 2026-08-13).

### The screen went to sleep mid-race

**If a countdown is running, it shouldn't.** The screen is held awake for the whole countdown, and released the moment the sequence ends. If it slept during a countdown, that's a bug worth filing.

**If you're in a race-manager count-up, it's supposed to.** After the gun, race-manager modes let the display sleep on purpose: a count-up is unbounded, an hour of racing is ordinary, and holding an OLED at full brightness for that long is a battery cost with nothing to show for it. The foreground service keeps timing regardless — wake the watch and the number will be right. See [Race Manager Mode](Race-Manager-Mode#the-screen-is-allowed-to-sleep-during-a-count-up).

### The screen is hard to read in bright sun

In ordinary light — indoors, overcast, shade — the app drives the panel to maximum brightness whenever a race is on screen, a large improvement over the automatic level there.

In bright sun it deliberately does the opposite. The override caps at the top of the *normal* brightness range — measured at 600 nits on an SM-R925U — while the same watch's automatic brightness can reach 1000 nits in a high-brightness range no app is allowed to request. So above roughly 3,000 lux the app **releases the override** and hands the panel back to automatic brightness ([#12](https://github.com/SailorDave17/race-timer/issues/12), shipped in PR [#278](https://github.com/SailorDave17/race-timer/pull/278); hysteresis at 2,000/3,000 lux so it doesn't flicker at the boundary, and a watch with no light sensor keeps the steady override). The final-ten pulse also moved to the background layer, so the digits hold full white throughout.

An earlier wrist-glance test in real sun (2026-08-03) had concluded a steady 600 nits was legible and peak brightness was never the binding constraint; the 2026-08-19 photograph analysis overturned that verdict, and [#100](https://github.com/SailorDave17/race-timer/issues/100) is **reopened**. If the screen still reads as illegible in sun, the contrast audit is the other live line of work — [#12](https://github.com/SailorDave17/race-timer/issues/12) / [#121](https://github.com/SailorDave17/race-timer/issues/121).

### The app was killed and I reopened it

You'll be offered **Resume** or **Start over**, showing that race's own clock, still counting. The app deliberately doesn't decide for you.

Recovery works in two quite different ways, and it matters which one you got:

| What happened | Recovery | What you should do |
| --- | --- | --- |
| **App killed, watch still on** | **Exact.** The monotonic anchor survived, so it's the same countdown to the same instant | Tap Resume and carry on |
| **Watch rebooted** | **Best-effort.** The monotonic clock reset, so the time was reconstructed from wall-clock | A yellow *"Recovered — tap Sync to confirm"* line appears. Tap Sync on the next visible signal |

That persistent line stays until you tap Sync, because it asks for an action a 3-second banner would vanish before you could take. A reconstruction is presented as awaiting confirmation, never as ground truth.

Lead-ins and Custom durations both survive a kill — the setting is encoded in the sequence id rather than stored beside it, so a killed run-up comes back in the right stage at the right alert value.

### It said "Saved race unreadable — starting fresh"

The app found a saved race it couldn't make sense of and told you rather than guessing. That's the designed behaviour: quietly substituting a plausible default is how a saved Custom race once came back as a US Sailing one — right-looking screen, wrong duration, wrong cues, no error.

Just pick your sequence and start. Nothing is wrong with the app.

### The Sync button disappeared

**You're in a lead-in run-up.** Sync is removed for the duration, and Stop takes the full width.

There's nothing to snap to yet — the sequence proper hasn't begun — and snapping 4:07 to 4:00 on a 3:00 sequence would silently delete seven seconds of the run-up. It's removed rather than greyed out because a control that takes the tap and does nothing reads as broken. See [Race Manager Mode](Race-Manager-Mode#sync-is-unavailable-during-a-lead-in).

### The clock jumped, or a notice said "Clock changed"

That's the app telling you it *ignored* a wall-clock change. The countdown is anchored to a monotonic clock, so an NTP correction, a time-zone crossing, or someone setting the time by hand can't shift the gun. The notice exists so a jump you might otherwise notice doesn't make you doubt the timer.

### The whole app rotated 180°

Not a Race Timer setting — the app doesn't declare a screen orientation at all, and holds no permission that could change one. It's a watch-level display rotation that gets stuck, and it survives a power cycle.

**Sort it out before you leave, not on the water.** The remedy needs adb from a computer, and *both* steps are required:

```bash
adb shell settings put system user_rotation 0    # persist the correct value
adb reboot                                       # apply it
```

Confirmed on hardware 2026-08-06: after this the watch booted upright **and** stayed upright when lifted off the charger. Wireless debugging is off after a reboot and needs re-enabling by hand.

**A reboot on its own does not fix it.** Measured — the watch came back up still upside down and stayed that way for about 50 minutes. The setting write is what makes the reboot work; rebooting alone just re-applies the same wrong value.

If it happens at a regatta with no computer to hand: **on the charger, a tilt corrects it temporarily.** Off the charger nothing does — which is the case that matters, since a race is always undocked.

Tracked as [#115](https://github.com/SailorDave17/race-timer/issues/115), closed 2026-08-10, and the app now warns you before a start when the display is rendering upside down ([#139](https://github.com/SailorDave17/race-timer/issues/139), shipped 2026-08-13).

> **On a normally-installed watch this appears not to happen.** Every sighting was on the
> development watch, which carries wireless ADB debugging as its working state. [#147](https://github.com/SailorDave17/race-timer/issues/147)
> ran the control arm on a watch installed from Play with debugging off and saw **none** over
> several days of use (closed 2026-08-16). A mechanism was measured that fits: an attached
> `UiAutomation` client captures the display rotation on connect and writes it back to the
> `user_rotation` setting on **teardown**, and on this watch those two differ, so a UI-hierarchy
> dump persists 180. That needs a host attached, which is why it does not reach a watch in the
> field. The repair above is kept because it costs nothing to know. If your watch has never
> been connected to a computer for development and you do see this, please say so on
> [#115](https://github.com/SailorDave17/race-timer/issues/115) — that observation would reopen it.

### The first cue of a race sounds slightly late

**Fixed.** The first cue's audio used to trail its own haptic by around 190 ms, and by up to
~580 ms on the very first race after launching the app. Both causes were found and shipped:
the cold case fell from 583 ms to **1 ms** ([#113](https://github.com/SailorDave17/race-timer/issues/113), 2026-08-04) by warming the
renderer at service creation, and the warm case from 152—188 ms to **0 ms**
([#114](https://github.com/SailorDave17/race-timer/issues/114), 2026-08-11) by starting the audio track once and writing each cue onto
a track already running. [#98](https://github.com/SailorDave17/race-timer/issues/98) closed on that measurement. There is no longer
any reason to launch the app early.

---

## Building and deploying

| Symptom | Cause | Fix |
| --- | --- | --- |
| `error: protocol fault (couldn't read status message): No error` on `adb pair` | Used the **connect** port instead of the **pair** port | The pair port is on the *Pair new device* sub-screen, next to the 6-digit code. This is the single biggest time sink in watch setup |
| Watch missing from `adb devices` after a reboot | The connect address changed | `adb mdns services` to rediscover. Pairing itself survives reboots; the address doesn't |
| `ping <watch-ip>` fails | Different network, or AP client isolation | Fix the network before touching adb |
| *No matching toolchains found* | The JVM 8 toolchain `:shared` declares isn't installed and the resolver didn't apply | Confirm the Foojay plugin block in `settings.gradle.kts` is intact — it downloads a matching JDK rather than failing |
| Gradle fails on JDK 11 or lower | AGP 8.2 requires JDK 17+ | Run Gradle on 17. CI installs both 8 and 17 for exactly this reason |
| A change appears to have had no effect on the watch | Stale APK on the device | Compare hashes — see below. Faster than re-debugging a fix that was never installed |
| Service dies shortly after start with `ForegroundServiceDidNotStartInTimeException` | A sticky restart delivering a null intent | `TimerService` returns `START_NOT_STICKY` on purpose. Read `CLAUDE.md` before changing it |

### Confirming which APK is actually on the watch

A successful build log is not evidence the watch is running that APK — a stale install, a failed incremental push, or a second connected device all look like success.

```bash
adb shell pm path com.racetimer.wear     # -> package:/data/app/.../base.apk
adb pull <that-path> ./on-device.apk
sha256sum ./on-device.apk wear/build/outputs/apk/debug/wear-debug.apk
```

Full deploy procedure: [`docs/watch-setup.md`](https://github.com/SailorDave17/race-timer/blob/develop/docs/watch-setup.md).

---

## Known open defects

Worth knowing before you race on it. All are tracked, and **this table is only as current as
its last edit** — the [issues board](https://github.com/SailorDave17/race-timer/issues/) is authoritative.

*Reconciled against the board 2026-09-01. On 2026-09-25 #233's row was replaced by its residual, #301.*

| Issue | Surface | Impact |
| --- | --- | --- |
| [#100](https://github.com/SailorDave17/race-timer/issues/100) | Watch | The max-brightness override caps around 600 nits and ignores the light sensor, so the screen does not get brighter as the sun does |
| [#12](https://github.com/SailorDave17/race-timer/issues/12) / [#121](https://github.com/SailorDave17/race-timer/issues/121) | Watch | The sun-legibility contrast audit is unfinished — some colour pairs have never been checked on a wrist in real sun |
| [#301](https://github.com/SailorDave17/race-timer/issues/301) | Watch | A long transient notice on three lines no longer clips (#233), but mid-race it squeezes the Sync and Stop buttons down to small pills |
| [#281](https://github.com/SailorDave17/race-timer/issues/281) | Phone | If Android recreates the console activity mid-race, the launch flow re-runs and offers no route back to the running race; the recovery tap ends it |

Five rows stood here after they had been fixed — #115, #96, #98, #13 and #16, all closed
between 2026-08-10 and 2026-08-16. The display-rotation warning, the pre-start Do-Not-Disturb
warning, the first-cue audio lead, the error-and-permission surface and the battery baseline
have all shipped. They are named here rather than silently deleted, because a defect list that
quietly loses rows reads no differently from one nobody maintains.

---

## FAQ

**Do I need my phone?**
No. Race Timer is standalone — no pairing, no Bluetooth link, no cell signal. A phone is needed only to set the watch up initially, and for Samsung watches that means the Galaxy Wearable app rather than the generic Wear OS one.

**Is it on the Play Store?**
The watch app is on Play's **internal testing** track — a signed release build installed from Play rather than sideloaded ([#79](https://github.com/SailorDave17/race-timer/issues/79), 2026-08-13). That track is invitation-only, up to 100 testers by email, so you need the owner to add your Google account. It is not on open release; that needs the 12-tester, 14-day closed-test clock ([#80](https://github.com/SailorDave17/race-timer/issues/80)). The phone console is not uploaded yet ([#214](https://github.com/SailorDave17/race-timer/issues/214)).

**Can I trust it for a real start?**
It runs on hardware and the timing core is covered by a JVM test suite CI runs on every change. But it's an aid: under the Racing Rules of Sailing the Race Committee's **visual** signals are definitive and sound signals are only for attention. Sail the flags, not the watch. And check the ringer isn't muted before you rely on the audio.

**Why does the timer sound different from the horn?**
Deliberately, and less than it used to. On US Sailing the blast *lengths* now match the horn — long above the minute, where the committee is signalling; short below it, where you're counting down. What still differs is the **count**: the three marks that move a flag (5:00, 4:00, 1:00) are doubled so you can tell them from the plain reminders at 3:00 and 2:00, where RRS 26 sounds one signal at each. The race-manager sequences drop the doubling and sound a single long at each mark, matching a real horn schedule, because there you're *sounding* the signals rather than reading them off your wrist.

US Sailing was short blasts throughout until [#117](https://github.com/SailorDave17/race-timer/issues/117) — that changed after sailing it. See [Race Sequences](Race-Sequences#us-sailing-5-4-1-go-rrs-26).

**What are the five quick light ticks?**
Sync ticks, counting *into* a signal. They give you a beat of warning before the mark — the only moment drift can still be corrected. They're deliberately shorter and weaker than any real blast so they can't be mistaken for one, even with the speaker off.

**Can I use a lead-in on a sailor sequence?**
No, and that's intentional. The Lead-in button only appears on race-manager sequences. A sailor has no signal box to sync to, and a sailor who armed one by accident would start their race late.

**Why does Custom have a 1-minute minimum?**
Below a minute there's no minute cue left to sound, and the shared final-minute tail would be truncated. A 1-minute race is one long blast at 1:00, the tail, and the gun.

**Does it handle rolling or chained starts?**
Not yet — one sequence at a time. It's on the roadmap.

**Where do I report a bug?**
[github.com/SailorDave17/race-timer/issues](https://github.com/SailorDave17/race-timer/issues). If it's a timing or feedback problem, say which watch and which sequence — several of the known defects are device-specific.

---

## Related

- [Getting Started](Getting-Started) — installing and running your first sequence
- [Race Manager Mode](Race-Manager-Mode) — the count-up clock and the signal-box lead-in
- [Building & Contributing](Building-and-Contributing) — toolchain and Gradle tasks

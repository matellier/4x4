# 4x4 interval timer: spec for the first gym test

Status: draft. Describes the code as it stands in `index.html` and what a first real workout should check. Items marked **Open question** are things the code or README does not settle, or that can only be answered on a real phone with a real watch.

## 1. Current behavior

Everything lives in one file, `index.html` (HTML, CSS and JavaScript, no build step, no dependencies). It is served from GitHub Pages and is meant to be opened in Bluefy on iPhone, because Safari has no Web Bluetooth.

### 1.1 Workout plan

| # | Phase | Length | Target (% of max HR) | Counts as hard |
|---|---|---|---|---|
| 1 | Warm-up | 10 min | 60–70 | no |
| 2, 4, 6, 8 | Hard 1–4 of 4 | 4 min each | 85–95 | yes |
| 3, 5, 7 | Recovery 1–3 of 3 | 3 min each | 60–70 | no |
| 9 | Cool-down | 5 min | 50–70 | no |

Total 40 minutes. The plan is fixed in code; there is no setting to change it.

### 1.2 Max heart rate

- Number input, default 162 bpm, clamped to 100–220 and rounded; an invalid entry falls back to 162.
- Saved in `localStorage` under `maxHR`.
- Target zones are computed live from the input, so changing it mid-workout changes the current target immediately.

### 1.3 Heart rate connection

- **Connect watch** opens the Web Bluetooth picker filtered to devices advertising the standard Heart Rate service, then subscribes to Heart Rate Measurement notifications.
- Parses 8-bit or 16-bit bpm from the flags byte. A value of 0 is treated as "no reading".
- A reading is "fresh" for 5 seconds. Without a fresh reading the screen shows `--`, uses the neutral background and gives no advice.
- If Bluetooth is not available, the status line says to open the page in Bluefy.
- Connecting a new watch while one is connected disconnects the old one first.

### 1.4 Reconnect after a dropout

- On `gattserverdisconnected` the current reading is cleared and the app retries the connection up to 20 times. Each failed attempt waits 3 seconds before the next. The status reads "Connection lost. Reconnecting...".
- Retries stop early if the user connects a different watch.
- After 20 failures the status reads "Disconnected. Tap Connect watch." Reconnecting then needs the picker again.
- The workout keeps running during a dropout. Time without a fresh reading does not count as time in zone.

### 1.5 Timer and controls

- **Start workout** creates the audio context, asks for a screen wake lock, beeps once and starts the warm-up.
- While running, the same button toggles **Pause** / **Resume**. Paused time is not counted.
- **Skip phase** jumps to the start of the next phase (finishes the workout if on cool-down).
- **End** asks for confirmation, then finishes the workout.
- A workout can be started without a watch connected.
- Timing uses elapsed wall-clock time, checked every 250 ms, not a tick counter. If the page is slowed or suspended, the next check catches up and may pass through several phases at once (each with its own beep).

### 1.6 Display

- Phase name, current bpm (large), target range in bpm, advice text and a countdown for the phase.
- Background during a workout with a fresh reading: blue below target, green in target, red above.
- Advice: "Push harder" (below, hard phase), "Below range" (below, other phases), "In the zone", "Ease off".

### 1.7 Beeps

- 880 Hz tones via Web Audio: 1 at start, 2 when a non-hard phase begins (recovery or cool-down), 3 when a hard interval begins, 4 when the workout ends.
- Beeps play when the new phase starts, not as a warning before it.
- The audio context is only resumed when **Start workout** / **Pause** / **Resume** is tapped.

### 1.8 Screen wake lock

- Requested at start and requested again whenever the page becomes visible during a workout. Released when the workout ends.
- Fails silently if the browser does not support it. There is no on-screen indication either way.

### 1.9 History

- Saved on finish (natural end or **End**) only if some hard-interval time was run. Ending during the warm-up, or skipping every hard interval, saves nothing.
- Each entry: date, time in zone during hard intervals, total hard-interval time run, average bpm and peak bpm.
- Average and peak are sampled at most once a second from fresh readings across all phases (not just hard ones), and not while paused.
- Last 50 workouts, newest first, in `localStorage` under `history`. Clearing the browser's website data deletes it.

## 2. Goals for the first gym test

The app has only been run with a simulated watch and clock. The first gym session should answer one question: **can a full 40-minute 4x4 workout be done with this app as the only timer, without touching the phone except to start it?**

Concretely, the test passes if:

1. The watch connects from Bluefy and live bpm shows within a few seconds.
2. The phase countdowns match a separate stopwatch to within a few seconds over the whole 40 minutes.
3. Beeps are heard at every phase change over gym noise (or the gap is recorded).
4. The screen stays on for the whole workout, or, if it locks, the timer and phase are correct when it is unlocked.
5. A deliberate Bluetooth dropout recovers on its own, and the workout carries on.
6. A history entry is saved whose numbers look plausible next to what the watch recorded.

Anything that fails is written down; fixes come after the test, not during it.

## 3. Out of scope for this test

- Changes to the workout plan, zones or max heart rate method.
- New features from the README's ideas list (bigger text, spoken cues, adjustable warm-up).
- Browsers other than Bluefy on iPhone, and Android.
- Heart rate monitors other than the one used for development.
- Accuracy of the watch's own heart rate readings.
- Exporting, syncing or backing up history.
- Accessibility, styling and layout polish.
- Medical or training advice. The app is not a medical device.

## 4. Test checklist

Before leaving: phone charged, ringer on (silent switch off), volume up, Bluefy installed, page loaded once at home, watch charged, a second timer (watch or stopwatch) for comparison. Note the phone model, iOS version and Bluefy version.

### 4.1 Heart rate connection

- [ ] Heart rate broadcast turned on at the watch; **Connect watch** shows the watch in the picker.
- [ ] Status shows "Connected: <name>" and bpm appears within ~5 s.
- [ ] Bpm on screen roughly matches the watch display at rest and during a hard interval.
- [ ] Background colour and advice text follow bpm against the target (blue / green / red).
- [ ] Changing max heart rate updates the target range shown.
- [ ] Bpm shows `--` within ~5 s of broadcasting being stopped on the watch.

### 4.2 Interval timing

- [ ] **Start workout** gives 1 beep and a 10:00 warm-up countdown.
- [ ] Each phase change happens at the right time against the second timer (note any drift at 10, 24, 40 min).
- [ ] Beep counts are right: 3 at each hard interval, 2 at each recovery and at cool-down, 4 at the end.
- [ ] Beeps are loud enough to hear in the gym.
- [ ] **Pause** stops the countdown; **Resume** continues from the same time.
- [ ] **Skip phase** moves to the next phase with the expected beeps (try once, e.g. during warm-up on a separate short run, so the main test stays a full workout).
- [ ] At the end a history entry appears with a time-in-zone, hard time close to 16:00, and plausible average and peak.

### 4.3 Screen lock

- [ ] With auto-lock left at its normal setting, the screen stays on for the whole workout.
- [ ] Lock the screen by hand for ~1 minute during a recovery, then unlock: phase and countdown are correct.
- [ ] Beeps still play after unlocking (see open questions).
- [ ] Bpm resumes after unlocking without having to reconnect.
- [ ] Switch to another app for ~30 s and back: same checks as above.

### 4.4 Reconnect after dropout

- [ ] Turn heart rate broadcast off on the watch for ~10 s, then back on: status shows "Connection lost. Reconnecting..." and then "Connected" without tapping anything.
- [ ] Note how long recovery took.
- [ ] Workout timer keeps running through the dropout.
- [ ] Walk out of range (or leave the phone across the room) for ~30 s and come back: same checks.
- [ ] Leave broadcast off for more than ~1–2 min: status ends on "Disconnected. Tap Connect watch.", and **Connect watch** works again mid-workout.

### After the test

- [ ] Write down every failure, with the time in the workout and what was on screen.
- [ ] Compare the saved history entry with the watch's own record of the session.

## 5. Open questions

1. **Wake lock in Bluefy.** Does Bluefy support `navigator.wakeLock`? The app gives no feedback if it does not. If not, should the plan be to set iOS auto-lock to Never for workouts, or to add a fallback?
2. **Behavior while the screen is locked.** Does Bluefy keep running JavaScript and Bluetooth notifications when the screen locks or the app goes to the background? If not, how much of the workout is lost, and does the catch-up after unlocking (several phases at once, several beeps at once) matter in practice?
3. **Time in zone after a suspension.** When the timer catches up after a gap, the whole gap is credited as in zone if the reading at that moment is fresh and in range. Is that acceptable, or should gaps never count?
4. **Audio after interruptions.** The audio context is only resumed when the start/pause button is tapped. Does it stay usable after a screen lock, a notification sound or a call? If not, beeps may stop silently for the rest of the workout.
5. **Beeps on the silent switch.** Web Audio on iPhone is muted by the silent switch. Is "turn the ringer on" good enough, or is another cue needed?
6. **Beeps before vs at a phase change.** The README says beeps come "before" a phase; the code beeps as the phase starts. Which is intended? A warning a few seconds before a hard interval may be more useful.
7. **Reconnect duration.** Retries are 3 s apart, but a single connection attempt may itself take longer, so the real total time before giving up is unknown. Is 20 attempts the right limit?
8. **Duplicate listeners on reconnect.** Each successful reconnect adds another listener to the heart rate characteristic. It is unclear whether Bluefy returns a new characteristic object each time (harmless) or the same one (readings handled more than once). Does this have any visible effect?
9. **Reconnect after "Disconnected".** Once retries give up, does the Bluefy picker show and connect the same watch again mid-workout without reloading the page?
10. **Which watch modes work.** The app was developed with one watch in its heart rate broadcast mode. Does broadcast mode stay on for a full 40 minutes, or does the watch stop it on its own?
11. **History average and peak.** These include warm-up, recovery and cool-down. Is that what should be recorded, or should they cover hard intervals only?
12. **Short or skipped workouts.** Ending in the warm-up saves nothing; skipping phases still saves an entry if any hard time was run. Is that the wanted rule?
13. **Changing max heart rate mid-workout.** Zones update immediately, which changes time-in-zone counting part way through. Should the input be locked during a workout?
14. **Date only in history.** Entries store the date but not the time, so two workouts on one day cannot be told apart. Is that fine?

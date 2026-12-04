# 4x4

Norwegian 4x4 interval timer with live Bluetooth heart rate, target zones and workout history. Runs on iPhone in Bluefy.

> **Status: untested prototype.** It has only been tested with a simulated watch and clock, never in a real workout. Expect changes over the coming weeks.

## What it does

- Connects to a heart rate monitor over Web Bluetooth (standard Heart Rate Profile) and shows live heart rate
- Tries to reconnect automatically if the connection drops (20 attempts, 3 s apart)
- Runs the workout plan below with a countdown for each phase
- Colors the screen by heart rate during a workout: blue below target, green in zone, red above
- Beeps at phase changes: 1 at start, 2 before an easy phase, 3 before a hard interval, 4 at the end
- Start, pause/resume, skip phase and end controls
- Asks iOS to keep the screen on (wake lock)
- Saves the last 50 workouts in the browser: time in zone during hard intervals, average and peak heart rate

## Workout plan

| Phase | Duration | Target (% of max HR) |
|---|---|---|
| Warm-up | 10 min | 60–70 |
| Hard intervals | 4 × 4 min | 85–95 |
| Recovery (between hard intervals) | 3 × 3 min | 60–70 |
| Cool-down | 5 min | 50–70 |

Total: 40 minutes. Max heart rate defaults to 162 bpm and can be changed in the app (100–220). The value is saved in the browser.

## Requirements

- A browser with Web Bluetooth. On iPhone that means Bluefy (App Store); Safari does not support Web Bluetooth.
- A heart rate monitor that broadcasts the standard Bluetooth Heart Rate Profile (developed with a Fitbit Charge 6 in heart rate broadcast mode)
- The page must be served over HTTPS (or `localhost`) for Bluetooth to work

## Usage

1. Open https://matellier.github.io/4x4/ in Bluefy.
2. Turn on heart rate broadcasting on the watch.
3. Tap **Connect watch** and pick the watch from the list.
4. Check your max heart rate, then tap **Start workout**.
5. Keep the page open and the screen on. Turn the ringer on to hear beeps.

## Hosting

The app is published with GitHub Pages from the root of the `main` branch:

**https://matellier.github.io/4x4/**

Open this address in Bluefy. Use the github.io address, not the github.com page for the repository or for `index.html`.

A public repository does not publish the site by itself. Pages has to be turned on once:

1. On github.com, open the repository and click **Settings**.
2. In the left sidebar, under "Code and automation", click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
5. After a minute or two, the page shows "Your site is live at…".

After each push to `main`, the site updates within a few minutes.

## Development

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript, with no build step and no dependencies. To edit it, change the file and reload the page.

Data is stored in the browser's `localStorage` under the keys `maxHR` and `history`. Clearing the browser's website data deletes it.

## Known gaps / to verify on a real iPhone

- [ ] Beeps play reliably during a workout (iOS may suspend the audio after a call, a screen lock or another app playing sound; the silent switch mutes it)
- [ ] The screen stays on in Bluefy (the code fails silently if wake lock is unsupported)
- [ ] Reconnection works after a real Bluetooth drop
- [ ] Behavior after the page has been suspended for a long time (it can skip through several phases at once)

## Ideas (not decided)

- Bigger text
- Spoken cues
- Adjustable warm-up length

## Safety

This is not a medical device. Stop if you have chest pain, dizziness or unusual shortness of breath.

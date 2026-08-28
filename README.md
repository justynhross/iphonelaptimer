# RC Lap Timer V1

A self-contained camera-based RC car lap timer designed to run in Safari on an iPhone.

## Access the app:
**Use the following link to access the app (created from github pages)**
[justynhross.github.io/iphonelaptimer](https://justynhross.github.io/iphonelaptimer/)

## What V1 does

- Uses the rear camera.
- Shows a draggable/resizable timing zone.
- Calibrates against an empty-track image.
- Detects motion only inside the timing zone.
- Requires motion for multiple frames before triggering.
- Requires the zone to clear before it can trigger again.
- Enforces a configurable minimum lap time.
- Uses camera-frame timing when Safari exposes it.
- Shows current, last and best lap.
- Shows live motion percentage and measured camera FPS.
- Exports lap results to CSV.
- Requests a screen wake lock when supported.

The first detected crossing starts the timer. The second crossing records Lap 1.

<!--
## Easiest iPhone test: GitHub Pages

Camera access normally requires HTTPS on iPhone. GitHub Pages is a convenient free host.

1. Create a new GitHub repository, for example `rc-lap-timer`.
2. Upload `index.html` from this folder to the repository root.
3. In GitHub, open:
   - Settings
   - Pages
   - Build and deployment
   - Source: Deploy from a branch
   - Branch: `main`
   - Folder: `/ (root)`
4. Open the generated `https://YOURNAME.github.io/rc-lap-timer/` address in Safari on the iPhone.
5. Tap **Start Camera** and allow camera access.
-->
## Track setup

1. Mount the phone so the camera remains stationary.
2. Point the camera at the start/finish area.
3. Drag the green timing zone over a narrow strip of track.
4. Make sure the track is empty.
5. Tap **Calibrate Empty Track**.
6. Tap **Start Session**.
7. Pass the car through once to start timing.
8. The next pass records Lap 1.

## Detection tuning

Default values:

- Trigger threshold: 18%
- Clear/reset threshold: 7%
- Minimum lap: 3.0 s
- Pixel brightness-change threshold: 24
- Trigger confirmation: 2 frames
- Clear confirmation: 3 frames

If it false-triggers:
- Make the timing zone smaller.
- Raise the trigger threshold.
- Keep moving shadows or spectators outside the zone.

If it misses the car:
- Lower the trigger threshold.
- Make the zone slightly larger.
- Improve lighting/contrast around the start-finish area.

If it triggers twice for one pass:
- Increase minimum lap time.
- Make sure the reset threshold is substantially below the trigger threshold.

## Important limitations

This is camera timing, so timing resolution is bounded mainly by camera frame rate:

- 30 fps: ~33.3 ms between frames
- 60 fps: ~16.7 ms between frames

The app asks for 60 fps but the browser/device decides what it actually provides. The on-screen Camera FPS number shows the effective callback rate.

For serious millisecond-level race timing, an IR photogate would be a better later-stage design.

<!--
## Recommended next test

Before adding more features, collect real-world data:

- actual iPhone model
- measured camera FPS
- typical lap time
- track lighting
- false-trigger rate
- missed-trigger rate
- motion % with empty track
- motion % when the car crosses

Those numbers will tell us how to tune V1.1.
-->
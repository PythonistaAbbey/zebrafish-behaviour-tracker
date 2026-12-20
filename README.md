# Abbey's Zebrafish Behaviour Tracker

Created and owned by **Abbey**. © 2026 Abbey. All rights reserved.

Live site: https://pythonistaabbey.github.io/zebrafish-behaviour-tracker/

A free, browser-based tool for scoring two adult zebrafish behaviour tests from video:

- **Novel tank test** (one fish, filmed from the front): time in the upper and lower halves, average speed, line crossings, freezing time and bouts, distance, latency to the upper half, trajectory plot and heatmap.
- **Shoaling test** (a group of fish, filmed from above): inter-fish distance, nearest and farthest neighbour distance, shoal area, time in shoal and shoal speed.

Results for each fish or trial can be saved, compared across groups (mean ± SD with one-way ANOVA) and exported to Excel or CSV.

## Any video format

Every video is first converted inside the browser to a standard MP4 (H.264, at most 960 px, a keyframe every 15 frames), so iPhone HEVC, MOV, AVI, MKV and other formats all work, and frame seeking during tracking is fast. Conversion uses [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) (`@ffmpeg/core` 0.12.10, loaded from jsDelivr the first time, about 31 MB, then cached). A 1-minute phone video takes roughly 40 seconds to convert on a laptop; a 5-minute video takes a few minutes. Conversion can be turned off on step 1.

## Privacy

Everything runs in your browser. Videos are never uploaded, and saved results stay in that browser's local storage. Export to Excel to keep a permanent copy.

## Recording tips

- Fix the camera on a stand; do not hold it by hand.
- NTT: film from the front, about 40 cm away, with the whole tank in view.
- Shoaling: film from directly above, over a plain surface that contrasts with the fish.
- Record the full session (5 to 6 minutes). You can then track any part of it: under "Part of the video to track", pick 2, 5 or 6 minutes, type a start and end time, or set them from the current frame. Exports record which part was tracked.

## Default settings

- Freezing: speed below 0.5 cm/s for at least 2 s
- Line crossing: the fish must pass the line by 0.5 cm
- Shoal: every fish has another fish within 7 cm (about 2 body lengths)

All of these can be changed in the app.

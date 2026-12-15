# OnMark

UGC framing monitor. Live at https://jui2411.github.io/onmark/

## Releasing an update
1. Edit `index.html`.
2. Bump the version in both `sw.js` (`VERSION`) and `index.html` (`id="ver"`).
3. Commit and push to `master`. Installed copies pick it up on next launch and show an "Update ready" button.

## Changelog
- 1.0.0 – First release: reference overlays (side by side, ghost, outline, wipe), pose match and light check, green screen and AI background preview, framing presets and guides, clean takes, saved setups, installable app.
- 1.0.1 – Takes are named with date and time (e.g. "OnMark 2026-12-11 1432 take-01.mp4"). Desktop app (OnMark.app) released; it loads this page, so web updates reach it automatically.
- 1.1.0 – Phone level: an iPhone page (/onmark/level) that uses the gyro to save and match the camera's tilt and sideways level per setup. The Mac app's Camera panel has a QR code to open it.
- 1.2.0 – Phone level: live camera view with a reference photo overlay (ghost or wipe). Each saved setup can keep a reference photo, snapped from the camera or chosen from Photos.
- 1.2.1 – Phone level: reference photos of any size or shape are shown whole (Photo shape / Camera shape), and can be dragged and pinched to line up. Size and position are saved with each setup.
- 1.3.0 – Director: clip library with a simple editor (upload videos, mark In/Out, save named clips), a shot list, and a looping clip beside the live view with Completed / Skip / Back (Enter, →, ←). Take names include the current clip.
- 1.4.0 – Director is always shown beside the live view and keeps looping (restarts itself if anything pauses it). Clips are also saved as video files in a folder (needs desktop app 1.1.0: 'OnMark Clips' next to OnMark.app by default, changeable).
- 1.5.0 – Sound while filming: upload sounds, set a start point, play on record, optional loop and mix into the take; the sound segment is saved next to each take. Takes auto-save to a folder (desktop 1.2.0: 'OnMark Takes' next to the app). Trim button opens a take in the clip editor.
- 1.5.1 – Reference can be a photo or screenshot (ghost, outline, wipe, side by side and pose match all work).

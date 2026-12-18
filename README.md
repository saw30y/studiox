# StudioX Expert Photo & Video Studio

## Deploy to GitHub Pages
1. Extract this ZIP.
2. Create a public GitHub repository (for example `studiox-expert`).
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
4. Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
5. Visit `https://YOUR-USERNAME.github.io/studiox-expert/` using Chrome on Android and choose Install app.

## Expert features in this build
- Photo: passport/ID/social presets, custom dimensions, JPG/PNG/WebP, target KB best-effort, fit/crop, rotate/flip, brightness, contrast, saturation, blur, sepia, grayscale.
- Video: multi-file import, clip selection, trim in/out, reorder, remove, per-clip speed and volume, transition selection, output aspect ratio, resolution, FPS, bitrate selection, title, watermark, music/voice-over mix, browser render to WebM.
- Creator: social cover and thumbnail designer, current frame capture, project settings JSON save/load.
- PWA offline app shell; files processed locally in browser.

## Important limitations
- Browser codec support varies. Export is WebM using MediaRecorder; this build does not guarantee MP4/H.264 output.
- Crossfade/wipe transitions are currently represented as clip settings; the renderer applies fade treatment, but is not a frame-accurate professional NLE transition engine.
- Video render is real-time and memory intensive. Large/long projects may fail on mobile; render shorter sequences.
- The music track is mixed where browser MediaRecorder/Web Audio support permits. Original clip audio support varies by browser.
- Project JSON saves edit settings, not the media files; reselect original files when reopening.
- No AI background removal, auto-subtitles, speech-to-text, object tracking, chroma key, multi-layer keyframes, advanced colour scopes or bundled FFmpeg engine yet.
- Photo file-size target is best effort. Passport rules vary by authority; check official specs.
- PWA installation/offline cache requires HTTPS hosting.

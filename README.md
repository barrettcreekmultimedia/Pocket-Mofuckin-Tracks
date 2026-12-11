# Pocket Tracks 1.5 — Complete GitHub Pages deployment

This is a complete standalone deployment. All nine sample tones and their corresponding source archive and license are embedded in index.html. No sample folder, external API, or build tools are required.

## Deploy from Android
1. Extract the ZIP using Files by Google or another file manager.
2. Open https://github.com/new in Chrome and create a new public repository, e.g. Pocket-Tracks-v15. Enable Desktop site if you cannot see the controls.
3. In the new repository, choose upload files and select all six extracted files together. Upload them to the repository root, not into an enclosing folder. Commit.
4. Settings > Pages > Deploy from a branch > main > / (root) > Save.
5. Open the HTTPS site shown in Pages, directly in Chrome. Tap Enable Mic, grant access, and make a test recording. To install, use Chrome's Install app or Add to Home screen option.

## Notes
- The HTML contains the recorder, alternate takes, deletion, audio I/O, pitch-to-instrument conversion, nine tones, and source/license download. The other four runtime files provide the app icon, manifest and offline caching. README is optional for runtime.
- Offline use is available after the first successful online load and service worker installation. Do not open the downloaded HTML directly for recording; use the HTTPS Pages URL.
- Browser/Android support for choosing individual Bluetooth input and output devices varies. Pair headphones in Android settings first. The app cannot bypass microphone permission.
- Recordings are local to the browser. A new repository path on the same GitHub Pages origin may see the same saved projects; a different origin/browser may not. Export a project backup before changing deployments.
- Sample source and GPL-2.0 license are available via Session settings inside the app. No additional upload is needed.

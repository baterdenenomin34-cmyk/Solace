# SŌLACE — personal offline audio library

A free, static Progressive Web App (PWA) for organizing audio files you own or are permitted to download.

## Features
- Import audio files from your device into IndexedDB.
- Offline access to imported files after the app shell has been cached.
- Custom playlists, renaming, and track organization.
- Playback controls, repeat-one, repeat-all, shuffle, and sleep timer.
- Media Session controls where supported by the browser/device.
- Save YouTube playlist links as references (no audio extraction).
- Export and import a library backup.

## Important limitations
- The YouTube importer saves a playlist URL only. It does not retrieve full playlist metadata or download/extract YouTube audio.
- Use audio files you created, own, or have permission to download and use. YouTube's own offline downloads are stored within YouTube and are not transferable as ordinary audio files.
- Background playback and lock-screen controls depend on Android/browser behavior. A native Android app would provide more reliable background playback.
- Browser storage can be cleared by the user or device. Export backups regularly.
- The PWA needs HTTPS hosting (or localhost) for service workers and installation. Opening `index.html` directly from a file manager is not enough.

## Publish with GitHub Pages
1. Create a GitHub repository and upload all files in this folder to its root.
2. In repository Settings → Pages, choose deploy from the `main` branch and `/ (root)`.
3. Wait for GitHub Pages to publish the site.
4. Open the HTTPS site in Chrome on Android.
5. Chrome menu (⋮) → Add to Home screen / Install app.

GitHub account and Pages availability are subject to GitHub's current terms. You can also host these static files on another HTTPS static host.

## Local development
Serve this folder from localhost using any static web server. Service workers do not work from a `file://` URL.

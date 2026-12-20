# StudyLeague — Personal Build

The same StudyLeague study app, rebuilt for **one person on one device**. No sign-in,
no account, no network calls, no social features. Everything you do stays in this
browser's local storage.

## What's in it

The interface uses an iOS-inspired visual layer with adaptive safe-area spacing and a compact, floating bottom navigation bar on phone-sized screens. The redesign is presentation-only: the existing app screens, controls, data model, and event handlers remain in place.

- **Home** — overall progress, streak, chapters left, quick stats.
- **Subjects** — the full Class 12 syllabus tree; tick chapters done by study method.
- **Focus & Time** — Pomodoro timer, breaks, daily goal, focus history.
- **Exams** — custom exam-prep chapters with due dates, priority and notes.
- **Settings** — theme, accent colour, compact mode, focus timings, data backup/restore.

Also included: chapter notes, to-dos, the activity registry, and a service worker so the
app shell works offline.

## What was removed

The social/multi-user layer is gone: the Google sign-in gate, the class league and its
leaderboard, the activity feed, the weekly challenge, direct messages, the notifications
inbox, shared notes, live presence, cloud sync and the remote-wipe listener. The Firebase
SDK is not loaded at all.

## Run it

It is a single static page.

```sh
# any static server works
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from disk also works in most browsers; a local server is
recommended so the service worker and the manifest behave normally.

## Your data

Progress, notes, to-dos, focus sessions and exam prep live in `localStorage` under this
origin. Use **Settings → Data → Export Backup** to download a JSON copy and **Import
Backup** to move it to another browser or device. **Settings → Danger Zone → Reset All
Data** erases everything on this device.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (markup, styles, scripts) |
| `manifest.webmanifest` | PWA manifest |
| `sw.js` | Offline app-shell cache |
| `version.json` | Build number the in-app update check reads |
| `icon-192.png`, `icon-512.png`, `studyleague-logo.png` | Icons |

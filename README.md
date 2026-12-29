# Booth Blitz — 45-Second Aim Arena

A single-file browser mini game designed for event booths: one tap to start, a 45-second run, big readable targets, and an instant rank screen made for screenshots and rematches.

![Booth Blitz](thumbnail.png)

## Play
Open `index.html` in any modern browser. No build step, no dependencies, no account, no network.

- **Blue target: +100** · **Gold target: +300** · **Pink ✕ decoy: −250** and combo reset
- Every 5-hit streak raises the combo tier (+50 per hit per tier); hit pitch rises with your streak
- Targets shrink, expire faster and spawn faster as the clock falls; the last 10 seconds pulse red with tick warnings
- 3-2-1-GO countdown, floating score popups, hit bursts, miss feedback
- Rank screen (S/A/B/C/D) with score, hits, accuracy, best streak and gold count — plus a ★ NEW BEST ★ badge when you beat yourself
- **Booth leaderboard:** save your 3-letter initials to a local Top-5 board and challenge the queue
- Mouse, touch and keyboard (Space to start, P to pause, F for booth fullscreen); pause overlay and mute built in; respects `prefers-reduced-motion`; final rank announced via `aria-live`
- Best score and leaderboard persist locally in the browser (`localStorage`)

## Why it fits a booth
Booth games fail when they take too long to explain or too long to finish. Booth Blitz fixes both: the rules fit on the start screen, a full run — countdown to rank screen — is about 50 seconds, the HUD is readable from a queue, and the rank + leaderboard screens give players a reason to immediately run it back or challenge a friend.

## Tech
Vanilla HTML/CSS/JavaScript in one self-contained file (~19 KB). Game feel comes from three tuned curves — spawn interval, target lifetime and target size — all driven by elapsed time. Sound effects are generated with WebAudio (no audio assets); there are no external assets, fonts, trackers or network calls, so it runs from disk, a USB stick, or any static host.

`demo-video.mp4` (70 s, 1280×720) is an offline-rendered demo of a full run with burned-in captions; the gameplay segment is a deterministic simulation of the exact game rules, rendered frame-by-frame because no browser capture was available in the build environment. It is labeled as such in the video.

## Status
Prepared for the Cloud9 x JetBrains Hackathon 2026, Category 3 (Event Mini Game). Not yet submitted.

**JetBrains session:** the project was opened and genuinely continued in JetBrains WebStorm 2026.3.2 (30-day trial activated Dec 29, 2026, valid through Jan 27, 2027). The booth fullscreen mode (button + F key), the `aria-live` rank announcement, and the fix for settlement elements leaking onto the start screen were edited in WebStorm; see `webstorm-session.png` and `.idea/`. The full headless assertion suite (countdown, hits, decoy, pause, finish, leaderboard, no start-screen residue, F-key fullscreen) passes after those edits. Playable demo: https://xu-booth-blitz.github.io/booth-blitz/

## License
MIT — see `LICENSE`. All names, artwork and presentation are original.

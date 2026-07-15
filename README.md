[Uploading README.md…]()
# Mat Elo

A rating tracker for jiu-jitsu rolls — logs match results and computes an Elo rating per roller.

![screenshot](docs/screenshot.png)
<!-- drop a screenshot of the leaderboard here -->

## What it does

Built for a jiu-jitsu group so they can track who's improving and settle "who'd win" debates with data instead of vibes.

- Leaderboard with insights — most active roller, current win streaks, biggest upsets
- Log a roll with a live preview of the rating change before you save
- Roster with belt/stripe tracking and optional starting-rating overrides (for rollers who join mid-stream above the default)
- Full editable roll history — edits and deletes automatically recalculate every rating after them
- Per-roller rating chart and head-to-head record
- JSON backup export/import, CSV export of the full roll log

## Tech stack

Single-file HTML/CSS/JS. No framework, no build step, no dependencies — the only external call is a Google Fonts link, and the app still works fine offline without it.

## Getting started

No install. Open `Mat Elo.html` in any modern browser. To share it with the group, either send the file directly or host it somewhere static (e.g. GitHub Pages) so everyone hits the same URL.

## Usage

Add rollers to the roster → after class, log each roll (who won, how) → check the leaderboard.

## Data & privacy

Everything is stored in the browser's `localStorage` (key `matElo.v1`). Nothing leaves the machine unless you export a JSON or CSV backup yourself.

## Known limitations

- No cross-device sync — each browser has its own local data. Use export/import JSON to move a roster or merge devices manually.
- No login or multi-user separation — anyone with access to the file/page can edit anyone's data.
- No weight-class filtering — deliberate, since Elo already normalizes for skill regardless of weight.

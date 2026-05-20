# Akshaya's Life — Netflix Clone (18th Birthday Edition)

A pixel-perfect, fully interactive Netflix clone built as a birthday gift for Akshaya's 18th birthday. The "show" is *Akshaya's Life* — 18 episodes, one per year of her life.

## Live Demo

Deployed on Vercel — open in any browser, no install needed.

## Features

- **Netflix intro animation** — canvas-based bar explosion, N logo zoom, red ribbon sweep
- **Tudum sound** — synthesized with Web Audio API (3 sine oscillators), no audio files
- **Profile selector** → home → show landing page → episode player flow
- **18 episodes** — one per year of Akshaya's life, each with a unique gradient, emoji, and description
- **Episode player** — progress scrubber, play/pause, next/prev, volume, fullscreen, keyboard shortcuts
- **Synthesized era music** — 5 ambient loops that change based on the episode's age (Lullaby → Whimsical → Upbeat → Indie → Cinematic)
- **Slideshow/video support** — drop photos into each episode's `photos[]` array or set a `video` path
- **Continue Watching** — progress persisted to `localStorage`, shown as a row on the home screen
- **My List** — toggle and persist episodes
- **Top 10 row** — Akshaya's Life plus her favourite shows
- **Trending Now** — Stranger Things, Gossip Girl, Manifest, The Summer I Turned Pretty, Monk
- **Search** — filters episode cards in real time

## Tech Stack

- Vanilla HTML + CSS + JavaScript (ES6+) — zero frameworks, zero npm, zero build step
- Web Audio API — all music synthesized in-browser
- `localStorage` — watch history, My List, episode progress
- Google Fonts CDN — Bebas Neue + Inter

## File Structure

```
index.html     ← entire app (single file)
CLAUDE.md      ← project spec and architecture notes
/photos/       ← drop episode photos here (referenced in EPISODES array)
```

## Adding Photos / Videos

Each episode in the `EPISODES` array has a `photos` array and a `video` field:

```js
{ n:1, age:0, title:'Year One', ..., photos:[], video:null }
```

- **Photos** — add file paths to `photos: ['photos/year1-a.jpg', 'photos/year1-b.jpg']`. The player shows a slideshow with auto-advance every 3.5s, dots, and arrows.
- **Video** — set `video: 'videos/year1.mp4'`. If a video is set it takes priority over photos.

## Keyboard Shortcuts (in player)

| Key | Action |
|-----|--------|
| Space | Play / pause |
| ← → | Seek ±10s |
| ↑ ↓ | Volume up / down |
| F | Fullscreen |
| N | Next episode |
| P | Previous episode |
| Escape | Exit player |

## Made with love for Akshaya's 18th birthday

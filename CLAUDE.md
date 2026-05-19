# Akshaya's Life — Full Netflix Clone (Birthday Edition)

## Project Overview
A pixel-perfect, fully interactive Netflix clone built as a birthday gift for Akshaya's 18th birthday.
Single index.html file. No frameworks, no npm, no build step. Opens in any browser.
The "show" is "Akshaya's Life" — 18 episodes, one per year of her life.

## Tech Stack
- Vanilla HTML + CSS + JavaScript (ES6+)
- Web Audio API — all music synthesized in-browser, zero audio files
- localStorage — persists watch history, My List, episode progress
- Google Fonts CDN — Bebas Neue (display), Inter (body)
- Zero external JS libraries, zero npm

## File Structure
index.html        ← entire app
CLAUDE.md         ← this file
/photos/          ← user drops photos here later (referenced by episode data)

---

## Screen Architecture

### Screen 0 — Netflix Intro Animation
Pixel-perfect replication of the real Netflix intro:
- Pure black screen
- Tiny Netflix "N" logo (SVG) centered, starts at scale(0.04)
- Rapid zoom: scale 0.04 → 1.6 → 1.0 over 650ms with cubic-bezier(0.25, 0.46, 0.45, 0.94)
- As N zooms past ~0.4 scale: red ribbon sweep via clip-path animation sweeps left-to-right
- At peak zoom: full-viewport red flash (rgba overlay, 80ms)
- N morphs/cross-fades into full NETFLIX wordmark
- Wordmark holds for 400ms then fades to black
- Tudum sound fires at zoom start (Web Audio API — spec below)
- Total duration: ~2.2s, then auto-advance to Screen 1
- Click anywhere = skip immediately

### Screen 1 — Profile Selector
Exact Netflix profile page:
- "Who's watching?" heading (Netflix Sans style)
- One profile card: red gradient avatar, ✨ emoji, "Akshaya" label
- Hover: avatar gets white border glow, slight scale up
- Click → loading skeleton flash (300ms) → Screen 2

### Screen 2 — Browse / Home
Full Netflix home UI. Every element functional:

#### Fixed Navigation Bar
- NETFLIX wordmark (red, left)
- Nav links: Home · TV Shows · Movies · New & Popular · My List
- Right side: search icon (expands inline search input on click), bell icon, avatar circle "A"
- On scroll past 80px: background transitions from transparent → #141414 with smooth transition
- Search: filters episode cards in real time by title/description as user types

#### Hero Banner (top 80vh)
- Background: deep dark gradient with red radial glow, large faded "18" text right side
- Show details: "Akshaya's Life" in large Bebas Neue, Top 10 badge, 99% Match, year, seasons, HD, rating badge (TV-G)
- Description: 2–3 sentences
- Buttons: ▶ Play (opens E1 in player) · + My List (toggles, persists to localStorage) · 👍 · ⓘ More Info (opens show detail modal)
- Maturity rating + content descriptors bottom-left of hero

#### Content Rows (below hero)
Row 1: "Continue Watching for Akshaya" — shows episodes opened before (pulled from localStorage), each card shows progress bar at bottom
Row 2: "Akshaya's Life — All Episodes" — all 18 episode cards
Row 3: "Because You Watched..." — same cards, different order (shuffle)
Row 4: "Top 10 in Memories Today" — 10 cards with large number overlays

Each row: horizontally scrollable, left/right arrow buttons appear on hover, smooth scroll behavior.

#### Episode Cards (the most important UI component)
Base state (not hovered):
- 16:9 ratio
- Unique gradient background per episode
- Emoji centered
- Episode number top-left (small, muted)
- Age badge top-right ("Age 7")
- If visited: red progress bar at bottom (pulled from localStorage)
- Title overlay at bottom

Hover state (after 400ms delay, like real Netflix):
- Card expands upward into a larger preview popup (1.4x scale, absolute positioned above)
- Preview popup contains:
  - Larger thumbnail area (same gradient, emoji bigger)
  - Auto-plays ambient music preview for that episode's era (fade in)
  - Below thumbnail: ▶ Play button · + My List · 👍 · 👎 icons
  - Episode title bold
  - Meta: "Age [N] · [Year] · [runtime]"
  - Match score + genre tags ("Heartwarming · Coming of Age · Family")
  - Episode description (truncated, 2 lines)
- Mouse leave: popup collapses back, music fades out

#### Show Detail Modal (More Info button)
Full Netflix-style modal overlay:
- Large hero image area (photo placeholder or gradient)
- Play button, My List, rating icons
- Show title, match %, year, seasons, HD, rating
- Full description
- Episode list below (all 18, scrollable) — each row: number, title, description, runtime, thumbnail
- Click any episode row → opens in player
- Genre tags, cast section (make up fun "cast": "Akshaya as Herself", "Mom as Best Supporting", etc.)
- X button closes modal

---

### Screen 3 — Episode Player
Full Netflix video player UI (no actual video — photo placeholder + music):

#### Player Layout
- Full black background
- Center stage: photo display area (16:9, placeholder with clear HTML comments for user to swap)
- Player controls overlay (fades out after 3s of inactivity, reappears on mouse move)

#### Player Controls Bar (bottom)
Exact Netflix player controls:
- Progress bar / scrubber: fake timeline, auto-advances over 60s per episode, draggable
- Time display: "0:32 / 1:00" (fake, synced to scrubber)
- Episode title top-left during playback
- Bottom left: ▶/⏸ · ⏭ (next episode) · 🔊 volume slider
- Bottom right: subtitles icon · fullscreen icon (real fullscreen API) · speed selector
- Top right: X to exit player

#### Keyboard Shortcuts (all functional)
- Space: toggle music play/pause
- ← →: seek scrubber ±10s (visual only)
- ↑ ↓: volume up/down
- F: fullscreen
- Escape: exit player → back to browse
- N: next episode
- P: previous episode

#### Episode Music
Each episode plays its era music (looping, synthesized). Music bar visualizer bottom-right (5 animated bars).

#### Auto-play Next Episode
At scrubber 100%: "Next Episode" countdown card appears (Netflix-style, bottom-right), 5s countdown with cancel button, then auto-navigates.

#### Progress Persistence
On every scrubber tick, save {episodeIndex, progress} to localStorage. "Continue Watching" row reads this.

---

## Web Audio API — Tudum Sound
```js
function playTudum() {
  const ctx = new AudioContext();
  const gain = ctx.createGain();
  gain.connect(ctx.destination);
  gain.gain.setValueAtTime(1.0, ctx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 1.4);

  [73.42, 146.83, 110].forEach((freq, i) => {
    const osc = ctx.createOscillator();
    const g = ctx.createGain();
    osc.type = 'sine';
    osc.frequency.value = freq;
    g.gain.value = i === 0 ? 1.0 : i === 1 ? 0.3 : 0.15;
    osc.connect(g);
    g.connect(gain);
    osc.start(ctx.currentTime + (i === 2 ? 0.05 : 0));
    osc.stop(ctx.currentTime + 1.4);
  });
}
```

## Web Audio API — Era Music System
Five synthesized ambient loops, each created on episode open, destroyed on exit.
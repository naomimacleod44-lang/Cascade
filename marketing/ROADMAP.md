# Cascade — Road to LIVE

Marketing version M0.5 | 2026-12-29

Goal: build a genuine audience and reach the account's LIVE eligibility threshold (target 50 followers; verify in app). No purchased followers or paid promotion initially.

## Roadmap
- [ ] M0.1 Brand foundation — branding approved; registration and username blocked until verification is available.
- [ ] M0.2 Content toolkit — overlay studio and launch kit implemented; export testing pending.
- [x] M0.3 First content batch — three staged actual-engine MP4s rendered; visuals and file format checked. Await creator review before publishing.
- [ ] M0.4 Public launch — publish and engage.
- [ ] M0.5 Creator Mode — promoted ahead of launch: integrated isolated game session, timed presets, selectable wonder, portrait canvas and audio capture. Code committed; browser verification pending.
- [ ] M0.6 Founding 50 — opt-in player recognition, milestone celebrations.
- [ ] M1.0 First official LIVE — verify access, test stream, announce launch.

## Identity
Preferred handle @PlayCascade; fallback @CascadeArcade (availability unverified).
Display name: CASCADE • Interactive Arcade
Tagline: Your chat. Your arcade.
Bio: 💎 Your chat. Your arcade. / ✨ 29 wonders to discover. / 🕹️ Road to our first LIVE.

## Content pillars
Satisfying gameplay, wonder discoveries, development updates, community choices, launch countdown.

## First three videos
1. Introduction: I'm building an arcade that TikTok controls. Show actual gameplay and invite viewers to follow for launch.
2. Spectacular cascade: show a real chain reaction; let the game audio shine.
3. Wonder reveal: tease a real discovery from the current build without inventing mechanics.

## Publishing workflow
Capture gameplay; crop to vertical; keep important text clear of platform UI; check audio rights; label simulated chat; export; caption; publish; track views, follows, comments and retention. Aim for 1–2 posts daily when sustainable.

## Development boundary
Marketing files stay in this directory; the game has an explicit creator-only API (index.html?creator=1) with an in-memory storage shim. Normal play uses existing preferences and permanent archive. Creator Mode must not disrupt normal gameplay. Do not claim live integration is working until tested.

## Creator Studio — first production pass
- Open `marketing/creator.html` after Pages deployment. The game engine is embedded in an isolated promotional session. No screen sharing or account login required.
- Meet Cascade: 17 seconds; Chaos: 15 seconds; Discovery Files: 20 seconds (Phoenix recommended first). Presets use actual game effects and label staged demonstrations.
- Choose preset; preview; record and download. Use MP4 if supported; WebM fallback. Inspect playback and sound before posting. Timing is staged, but physics are randomized.
- Offline launch edition prepared separately with embedded Phoenix and Stellar Overload art and relevant audio assets. GitHub Pages returned 404 on the first checks; local browser binary unavailable. JavaScript syntax checked and isolated game simulation tested during rendering; direct browser recording still requires an interactive test.
- Account is still awaiting phone verification; no need to delay production.

## First content batch — 2026-12-29
- 001 Meet Cascade (~17s)
- 002 Cascade Chaos (~15s)
- 003 Phoenix Discovery (~20s)
- Actual engine run at simulated 60Hz, 30fps output, portrait 1080×1920 H.264/AAC. Source artwork and sound effects reused; procedural collision sound events mixed offline. Reviewed sampled frames, format, and audio levels. Videos kept in the creator's private saved files, not committed to the public repository.

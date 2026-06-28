# 🎮 BRICK BREAKER DX

<div align="center">

![Brick Breaker DX](https://img.shields.io/badge/Game-Brick%20Breaker%20DX-ff2e7e?style=for-the-badge&logo=game-jolt)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript)
![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-39ff7a?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-00e5ff?style=for-the-badge)

**A futuristic neon arcade Brick Breaker — built entirely in vanilla HTML5 Canvas with zero external dependencies.**

[▶ Play Now](#-play-now) • [Features](#-features) • [Controls](#-controls) • [Power-Ups](#-power-ups) • [Screenshots](#-screenshots)

</div>

---

## ▶ Play Now

Just open `index.html` in any modern browser — no server, no install, no dependencies.

```
git clone https://github.com/thoratpratik2323-hue/The-Great-Game.git
cd The-Great-Game
# Open index.html in your browser
```

Or play directly on **[GitHub Pages](https://thoratpratik2323-hue.github.io/The-Great-Game/)** *(if enabled)*

---

## ✨ Features

### 🕹️ Gameplay
- **7 unique brick patterns** — rows, diamond, checkerboard, arrow, ring, cross, zigzag
- **Tough bricks** (2 HP) and **Bomb bricks** 💣 that chain-explode nearby bricks
- **Boss battles** every 5th level — boss moves, shoots projectiles, has a health bar
- **Combo multiplier** up to ×8 — chain brick hits for massive score
- **3 difficulty modes** — Easy, Normal, Hard with different speeds and lives

### 🎨 Visuals
- Full **neon futuristic aesthetic** — glowing bricks, corona ball, pulsing paddle
- **Perspective grid background** that changes color every level
- **Twinkling star field** + drifting **nebula blobs**
- **Scanline overlay** for that authentic retro-CRT feel
- **Screen shake**, **color flash**, **freeze frames** on big hits
- **Particle explosions** — brick fragments fly with gravity
- **Ball trail** — 14-point glowing trail that shifts gold → magenta with heat
- **Cinematic level transitions** — radiating rings + zoom-in level number

### 🔊 Audio
- **Procedural background music** — bass, melody, hi-hat looping at increasing BPM
- **17 unique SFX** — every event has its own sound (brick hit, laser, bomb, boss, etc.)
- All audio via **Web Audio API** — zero external files
- **Mute toggle** with 🔊 / 🔇 button

### 🏆 Meta
- **Top-5 Leaderboard** saved in localStorage with custom 3-letter names
- **7 Achievements** with mid-screen popup banners
- **Animated score ticker** that smoothly counts up
- **Floating score popups** at brick positions
- **Milestone banners** — "COMBO x5!", "ON FIRE! 🔥", "UNSTOPPABLE!! ⚡"

---

## 🎮 Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Move Paddle | `← →` or `A D` | Move mouse / drag finger |
| Launch Ball | `SPACE` | Click / Tap |
| Fire Laser | `SPACE` *(with laser active)* | Click |
| Pause | `P` or `ESC` | — |
| Mute | `M` | Click 🔊 button |
| Name Entry | `↑ ↓` change, `← →` cursor, `ENTER` confirm | — |
| Restart (Game Over) | `ENTER` | Click button |

---

## ⚡ Power-Ups

| Icon | Name | Effect |
|---|---|---|
| **W+** | WIDE | Paddle becomes 1.5× wider |
| 🐌 | SLOW | Ball slows down temporarily |
| ⊕ | MULTI | Splits into up to 7 balls |
| ⚡ | LASER | Auto-fires lasers every few frames |
| 🔥 | FIRE | Ball burns through bricks without bouncing |
| ↕ | GRAV | Flips gravity direction |
| ♥ | LIFE | +1 extra life |
| ❓ | CHAOS | Random mayhem — ball speed chaos + bonus powerups |
| 🧲 | MAGNET | Catches ball on paddle, aim and release manually |
| 🛡 | SHIELD | Creates a barrier at the bottom of the screen |

---

## 🏅 Achievements

| Achievement | How to Unlock |
|---|---|
| ⚔️ FIRST BLOOD | Destroy your first brick |
| 🔥 ON FIRE | Reach a 10× combo |
| ⚡ UNSTOPPABLE | Reach a 20× combo |
| 🎯 SHARPSHOOTER | Get 5 laser kills in one life |
| 💪 SURVIVOR | Reach Level 5 with 3 lives remaining |
| 👑 BOSS SLAYER | Defeat a boss |
| 🌀 MULTIBALL! | Have 5 balls on screen at once |

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5 Canvas API** | All rendering — 800×600 logical coords scaled to fill window |
| **Vanilla JavaScript** | 100% plain JS, no frameworks |
| **Web Audio API** | Procedural music + all SFX, no audio files |
| **localStorage** | Leaderboard persistence |
| **CSS** | Minimal — just canvas fullscreen + mute button |

**Zero external dependencies. Zero assets. One file.**

---

## 📁 Project Structure

```
The-Great-Game/
│
└── index.html        ← The entire game (HTML + CSS + JS, ~1800 lines)
└── README.md         ← This file
```

---

## 🚀 Performance

- Offscreen canvas pre-rendering for background (nebulas, vignette, grid)
- `shadowBlur` minimized — only used where visually critical
- Star count optimized to 50
- `requestAnimationFrame` loop — smooth 60 FPS

---

## 📜 License

MIT License — free to use, modify, share.

---

<div align="center">

Made with ❤️ and lots of neon  
**[⭐ Star this repo if you liked it!](https://github.com/thoratpratik2323-hue/The-Great-Game)**

</div>

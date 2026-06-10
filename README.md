# ⚡ NEON VORTEX

**A juicy neon arena shooter that runs in your browser. No install, no dependencies — just pure Canvas + WebAudio.**

🎮 **[PLAY IT NOW →](https://edwardxiong2027.github.io/neon-vortex/)**

![status](https://img.shields.io/badge/engine-none%20%E2%80%94%20pure%20canvas-27e8ff)
![deps](https://img.shields.io/badge/dependencies-0-7dff3d)
![size](https://img.shields.io/badge/total%20size-%3C50KB-ff3df0)

## What is this?

Survive an endless swarm in a physics-warping energy grid. Chain kills to build a ×10
score multiplier, grab power-ups from the wreckage, and take down the **Titan** boss
that warps in every minute with its radial bullet hell.

- 🌌 **Living grid** — the battlefield is a spring-physics mesh; every bullet, explosion and bomb ripples through it
- 💥 **Maximum juice** — particles, screen shake, slow-mo deaths, hit-flash, score popups
- 🔗 **Combo system** — kill fast to climb to ×10; get hit and it all resets
- 👹 **Six enemy types + escalating bosses**, each with distinct AI
- ⚡ **Power-ups** — triple shot, rapid fire, shield, bombs, extra lives
- 🎵 **Procedural synthwave** — music and every sound effect synthesized live with WebAudio (zero audio files)
- 📱 **Mobile ready** — twin virtual thumbsticks + bomb button
- 🏆 Local best-score persistence

## Controls

| Input | Action |
|---|---|
| `WASD` / arrows | Move |
| Mouse | Aim · hold to fire |
| `Space` / right-click | Bomb (clears the screen) |
| `P` / `Esc` | Pause |
| `M` | Mute |
| 📱 Left thumb / right thumb | Move / aim & fire |

## Run locally

No build step. Either open `index.html`, or:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Tech

Two HTML files. Zero frameworks, zero libraries, zero assets. The grid simulation,
particle system, enemy AI, synth music sequencer and sound effects are all
hand-rolled in ~1,000 lines of vanilla JavaScript.

---

*Built with [Claude Code](https://claude.com/claude-code).*

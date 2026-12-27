# Mario — Classic 2D Arcade Platformer

A classic **side-scrolling 2D arcade platformer** inspired by retro NES/arcade jump-and-run games — built for smooth mobile touch controls and fast replayability.

> **Status:** Repository Initialized (`v0.1.0`)

---

## Core Arcade Gameplay (Planned)

- **Responsive Side-Scrolling Controls:** Move left/right, jump (with variable jump height & coyote time), and dash/run.
- **Classic Platformer Mechanics:**
  - Brick & question-mark mystery blocks (coins, power-ups)
  - Moving platforms, pipes, and pitfalls
  - Stompable enemies (Goomba-style walkers, shell enemies)
  - Power-ups (Mushroom / growth, Star invincibility, Fireball projectile)
- **Scoring & Levels:**
  - Coins, combo stomps, countdown timer, and end-of-level flagpole/goal
  - Progressive worlds/stages with increasing speed and hazard variety
  - Lives, checkpoints, and high-score tracking
- **Retro-Clean Visuals & Audio:**
  - Crisp pixel/vector-style sprites with parallax skies & clouds
  - Punchy arcade SFX (jump, coin chime, stomp, power-up, level clear)

---

## Project Structure

```text
Mario/
├── AGENTS.md      # Cross-agent repo rules (auto-push after every task)
├── README.md      # Project overview & roadmap
└── .gitignore     # Excludes secrets, build artifacts & IDE/engine caches
```

---

## Roadmap

- [x] Initialize `Mario` repository & documentation on GitHub
- [ ] Choose engine (**Flutter + Flame** for instant Android APK builds or **Unity 6 2D**)
- [ ] Prototype movement, jumping, gravity, and tile collisions
- [ ] Add coins, mystery blocks, and stompable enemies
- [ ] Add power-ups, HUD (score/coins/lives/timer), and level clear goal
- [ ] Build & test APK on Android device

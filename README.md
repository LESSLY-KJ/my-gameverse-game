# FIRST SIGNAL

A 3D Interstellar-inspired space survival and voyage game built with Three.js in a single self-contained HTML file.

**Play Live:** https://first-signal-7gz5.onrender.com/  
**Developer:** Lessly KJ (GAMEVERSE AI — Sri Ramakrishna College of Arts & Science)

## Story
Humanity receives a repeating signal from beyond our Solar System. Carry the message chip past Earth, the Moon, Mars, Jupiter, Saturn, Uranus, Neptune, and a supermassive black hole—fighting through hostile bot fleets, the Warden Gunship, and the Alien Mothership—to reach the wormhole and deliver humanity's first signal.

## Features
- **3D Solar System Voyage:** Procedurally painted planets, Saturn's rings, asteroid belt, black hole gravity well, nebula clouds, and wormhole destination.
- **Cinematic Intro & Outro:** Animated story sequences with embedded narration, SFX, and a themed boot loading screen.
- **3 Combat Abilities:**
  - **Power Shot** — 10 heavy piercing shots (`15s` cooldown)
  - **Hyper Beam** — 2-second clearing laser (`22s` cooldown)
  - **EMP Pulse** — Wipes enemy bullets and stuns nearby bots (`20s` cooldown)
- **Difficulty Modes & Double-Puzzle Repairs:**
  - **Easy** — `2` repairs (`2` different repair puzzles each), `1×` score
  - **Medium** — `1` repair (`2` different repair puzzles), `1.5×` score
  - **Hard** — `1` repair (`2` different repair puzzles, `50%` health recovery), `2×` score
- **5 Repair Mini-Games:** Wire repair, Reboot sequence, Fuel line routing, Antenna wave tuning, and Engine calibration.
- **Desktop & Mobile Support:** Responsive HUD, desktop corner keycap dock, touch controls with speed-lock, auto-pause on tab switch, and per-difficulty best score & fastest time tracking.

## Controls
| Action | Desktop | Mobile |
|---|---|---|
| Thrust / Brake | `W` / `S` (or `↑` / `↓`) | Joystick *(hold forward 1.5s or tap lock icon to lock speed)* |
| Steer | `A` / `D` (or `←` / `→`) | Joystick |
| Strafe | `Q` / `E` | — |
| Shoot (auto-aim) | Click / `J` / `F` | `HIT` |
| Power Shot | `Space` / `Shift` | `POWER SHOT` |
| Hyper Beam | `X` / `B` | `HYPER BEAM` |
| EMP Pulse | `Z` | `EMP PULSE` |
| Pause / Mute | `P` or `Esc` / `M` | `Ⅱ PAUSE` / Sound button |

## Tech Stack
- **Single-file HTML5 / CSS3 / Vanilla JS** (`index.html`)
- **Three.js** (`r149`) for 3D rendering and **Canvas 2D / Web Audio API** for HUD, procedural textures, cutscenes, and audio
- **Hosting:** GitHub → Render Static Site

## Built With AI (GAMEVERSE AI)
Developed collaboratively with AI coding assistants (Claude and Google Antigravity) for rapid prototyping, procedural art/shader design, audio integration, gameplay balancing, and debugging.

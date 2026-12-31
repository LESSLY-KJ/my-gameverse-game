# FIRST SIGNAL

A 3D sci-fi space survival and voyage game built with Three.js and Web Audio.

**Play Live:** https://first-signal-7gz5.onrender.com/  
**A game by:** Lessly KJ (GAMEVERSE AI — Sri Ramakrishna College of Arts & Science)

## Story
Humanity receives a repeating signal from beyond our Solar System. Carry the message chip past Earth, the Moon, Mars, Jupiter, Saturn, Uranus, Neptune, and a supermassive black hole—fighting through hostile bot fleets, **The Warden** gunship, the **Alien Mothership**, and its **Ultra Mothership** second form—to reach the wormhole and deliver humanity's first signal.

## Features
- **3D Solar System Voyage:** Procedurally painted planets with Earth's translucent cloud layer, Saturn's rings, cratered procedural asteroids, a black hole gravity well with the real **NASA Chandra Perseus Cluster** black-hole sonification (`audio/blackhole.mp3`, credit: NASA/CXC/SAO/SYSTEM Sounds), nebula clouds, and a wormhole destination.
- **Cinematic Intro, Defeat & Outro:** Fully procedural **Deep-Space Observatory Lab** with overhead signal monitors, commercial-style **2D microchip reveal** (`FS-01` pulsing PCB traces), seamless Earth-launch-to-space transition, **imaginary alien exoplanet** arrival (bioluminescent oceans, auroras, icy ring), upgraded **Solar System hologram** (reusing real procedural planet textures, glowing orange Sun, darker Earth), calm alien close-up, embedded `en-GB-RyanNeural` male narration & SFX, themed loading screen, and `FSTitle`-styled `A GAME BY LESSLY KJ` / `FIRST LIGHT` credits.
- **3 Active Combat Abilities:**
  - **Power Shot** — 10 heavy piercing shots on tap (`15s` cooldown)
  - **Hyper Beam** — 2-second clearing laser (`22s` cooldown)
  - **EMP Pulse** — Wipes enemy bullets and stuns nearby bots (`20s` cooldown)
- **4 Timed Powers & 7 Permanent Ship Upgrades:**
  - Timed: **BOOST** (`1.75×` speed for `10s`), **HEAL** (`+30%`), **SHIELD** (`100%` protection with flash/ping feedback), **TRIPLE** shot.
  - Permanent 3D ship modules: Triple Shot, Orbital Blades, Chain Lightning, Rapid Fire, Magnet & Speed, Piercing Bolts, and Nano Repair.
- **Mid-Route Risk-Reward Systems:** Planet gravity slingshots & bonus warp rings (`1.5×` speed burst + `-3s` cooldown cut, randomized X offset per run), close-dodge **Graze / Overdrive (`1.7×` fire rate)**, **Gold Supply Drone** (shoot with auto-homing bolts or fly through to catch for `+750`, `+50%` HP & `-5s` cooldown cut), and an **AAA Medals Trophy Vault** (`15` difficulty-tiered medals with custom SVG crests, white lock icons, and `★ NEW` badges).
- **Rich Menu & Science Info:** Expanded **Your mission** and **Real or fiction** pages (crediting the real NASA/CXC/SAO/SYSTEM Sounds Perseus Cluster black-hole sonification alongside synthesized Voyager/Juno-inspired planetary hums), plus lazily rendered **3D orthographic Info planet icons** (no polar stretching), glowing spotless orange Sun, and procedural Asteroid Belt.
- **Difficulty Modes & Double-Puzzle Repairs:**
  - **Easy** — `2` repairs (`2` puzzles each, `100%` HP recovery), `1×` score
  - **Medium** — `1` repair (`2` puzzles, `100%` HP recovery), `1.5×` score
  - **Hard** — `1` repair (`2` puzzles, `50%` HP recovery), `2×` score
- **Boss Encounters:**
  - **The Warden** — `200 HP` (retreats at `65%` / `130 HP` and returns later, tracks boost speed smoothly, stays clear of Saturn's rings)
  - **Alien Mothership → Ultra Mothership** — `140 HP` + `300 HP` (`440 HP` total, Phase 2 adds armor, teleportation, and extra volleys)
- **5 Repair Mini-Games:** Wire repair, Reboot sequence, Fuel line routing, Antenna wave tuning, and Engine calibration.
- **Desktop & Mobile Polish:**
  - Pause menu with **Master Volume slider (`0–100%`)**, **Installed Upgrades** summary, structured controls guide, and auto-pause on tab switch.
  - Per-difficulty **Best Score**, **Fastest Clear**, and **Top-5 Run History** saved locally in `localStorage`.
  - Low-health visual & heartbeat cues synced by HP percentage (`≤ 30%` red bar/vignette + damage smoke + slow heartbeat; `20%` deep crimson; `≤ 10%` max crimson + blinking critical bar + fast heartbeat).
  - Non-blocking top victory/escape banners and floating damage-cause popups (`-20% ASTEROID`, `-20% PLANET`, `-5% SHOT`, etc.).

## Controls
| Action | Desktop | Mobile |
|---|---|---|
| Thrust / Brake | `W` / `S` (or `↑` / `↓`) | Joystick *(hold forward `1.5s` or tap lock icon to lock speed)* |
| Steer | `A` / `D` (or `←` / `→`) | Joystick |
| Strafe | `Q` / `E` | — |
| Shoot (auto-aim) | Click / `J` / `F` | Fixed bullet buttons (tap or hold) |
| Power Shot | `Space` / `Shift` | `POWER SHOT` |
| Hyper Beam | `X` / `B` | `HYPER BEAM` |
| EMP Pulse | `Z` | `EMP PULSE` |
| Pause / Mute | `P` or `Esc` / `M` | `Ⅱ PAUSE` / Sound button |

## Engineering & Collision Safety
- **Swept Collisions (`pathDist` & `relDist`):** Player bullets, enemy shots, Gold Supply Drone hits, asteroids vs player, and enemies vs player all use frame-swept segment checks (including relative-motion sweeping) to prevent tunneling at high speed or low FPS.
- **Realistic Hitboxes & Cover:** Planet spheres block both player and enemy shots for tactical cover (while Saturn's translucent rings remain shoot-through). Player hitbox scales with visual ship evolution (`r = 36 / 42 / 47 / 52`).
- **Stability, Mobile Perf & Accessibility:** Dual-CDN Three.js fallback (`jsDelivr` → `unpkg`), structured `SIGNAL INTERRUPTED` crash-stop handler with Reload button, foreground texture recovery (`refreshTextures()`) + auto-resolution self-heal after mobile screen-off/rotate, background `visibilitychange` auto-pause, low-end mobile mini-bot optimization (reduced draw calls/glow overdraw + material disposal), staggered/capped final-boss explosions without compositor blur stalls, single right-side mobile fire button, responsive joystick steering while speed-locked, stereo right-panned black-hole gravity audio (`StereoPannerNode`), swept `pathDist` planet/hazard collision checks, paused 3D rendering behind outro/credits films, unified `FSTitle` typography, `aria-label` controls, and `prefers-reduced-motion` support.

## Tech Stack
- **Single-file HTML5 / CSS3 / Vanilla JS** (`index.html`, `~135 KB` gzipped) with lazy-loaded binary MP3 audio in `audio/` (`10×` faster initial load on slow mobile networks!)
- **Three.js (`r149`)**, **Canvas 2D**, and **Web Audio API** (master gain bus + embedded SFX/narration)
- **Hosting:** GitHub → Render Static Site

## Built With AI (GAMEVERSE AI)
Developed collaboratively with AI coding assistants (Claude and Google Antigravity) for rapid prototyping, procedural textures/shaders, audio design, collision auditing, balancing, and debugging.

# Sky Courier

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/L1yqqq/sky-courier/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/L1yqqq/sky-courier/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

Entered in [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200) on make.fun.

**One file. Three hearts. How far can you fly?**

Sky Courier is a lightweight, joyful flight game built entirely in a single HTML file of approximately 33 KB. Every sprite is drawn from code, every sound is synthesized, and the entire game runs offline.

Take to the skies as a mail-delivering pilot. Thread golden rings, collect stars to refuel your boost, and navigate between thunderheads and birds as the world grows increasingly challenging.

No dependencies. No build step. No external assets. Just open the file and fly.

## Quick Start

Open `index.html` in a modern web browser to start playing.

On macOS, you can also launch the game from your terminal:

```bash
open index.html
```

Alternatively, double-click `index.html` to open it in your browser.

The game requires no installation, local server, or internet connection.

## How to Play

Your goal is to fly as far as possible, collect stars, pass through golden rings, and build combos while avoiding obstacles.

Flight speed and difficulty increase over time. Manage your boost energy, aim for PERFECT ring passes, and keep your three hearts intact as you chase a new high score.

### Controls

| Action | Control |
| --- | --- |
| Steer | Arrow keys / WASD |
| Mouse control | Click and drag |
| Touch control | Touch and drag |
| Boost | Hold Space |
| Pause | P or the ⏸ button |
| Restart | Enter |
| Toggle sound | 🔊 button |
| Air brake | Hold B |
| Landing gear | G |
| Camera view | C (normal / close-up / wide) |

Boosting consumes energy and raises the scoring rate to 1.6×. Collect stars to replenish your boost energy.

Sound effects are synthesized in real time and disabled by default.

## Scoring and Game Mechanics

### Scoring

| Action | Reward |
| --- | --- |
| Fly continuously | Points based on distance and speed |
| Collect a star | +40 points and +16 boost energy |
| Pass through a golden ring | +100 points |
| Thread the exact center of a ring (PERFECT) | +150 points |
| Collect consecutive pickups | Combo bonus, up to ×12 |
| Activate boost | 1.6× scoring rate while consuming boost energy |

### Survival and Progression

- Start each run with three hearts.
- Colliding with a thunderhead or bird costs one heart.
- Consecutive pickups build combos and award bonus points.
- Flight speed and difficulty increase over time.
- Your best score is saved locally.

Balance speed, precision, and energy management to make the most of every run.

## Features

### Procedural Canvas Graphics

All visuals are rendered using the Canvas 2D API, with `devicePixelRatio` scaling for different display pixel densities.

Every sprite is drawn directly from code, including:

- The airplane, pilot, and scarf.
- Thunderheads and lightning.
- Birds, golden rings, and collectible stars.

No image assets are required.

### Dynamic Flight Environment

- Multi-layer parallax clouds, hills, and sea.
- A gradual dawn → noon → dusk sky cycle.
- Particle-based exhaust trails and pickup bursts.
- Floating score text and visual feedback.
- Screen shake and hit-flash effects.

### Synthesized Audio

All sound effects are generated using the Web Audio API (WebAudio).

No audio files are required, and sound can be toggled during gameplay.

### Responsive Controls

The responsive layout supports desktop computers, phones, and tablets.

Play with a keyboard, mouse, or touch screen without requiring additional input devices.

### Fully Offline

The entire game is self-contained in a single HTML file:

- Approximately 26 KB in size.
- Zero external dependencies.
- Zero external resource references.
- Zero image or audio assets.
- No network connection required.
- No installation or build process.

## Technical Overview

| Component | Implementation |
| --- | --- |
| Application | Single-file HTML |
| Game logic | JavaScript |
| Rendering | HTML5 Canvas 2D |
| Display scaling | `devicePixelRatio` |
| Audio | Web Audio API |
| Input | Keyboard, mouse, and touch |
| Layout | Responsive design |
| Score persistence | Local storage of the best score |
| Testing interface | `window.__skyCourier` |
| External dependencies | None |

## Project Structure

```text
index.html    # Self-contained game, including logic, rendering, and audio
README.md     # Project documentation
```

All game functionality is contained within `index.html`. No additional runtime files are required.

## Testing and Debugging

Sky Courier exposes its game state through `window.__skyCourier`, providing an entry point for automated testing and debugging.

To inspect the exposed game state, open the browser's developer console and enter:

```javascript
window.__skyCourier
```

JavaScript syntax validation has been completed successfully.

This validation confirms syntax correctness; it does not establish comprehensive gameplay test coverage or cross-browser and cross-device compatibility.

## GTA-Style Flight Systems

- **Throttle & stall:** boosting and air-braking manage your throttle; a steep climb at low throttle bleeds airspeed, triggers a stall warning with buffet shake, and demands a dive to recover.
- **Landing gear & island docks:** press G to drop the gear (it adds drag). Fly low over an island dock with gear down for a touchdown bonus, full energy, and a repaired heart — forget the gear and you splash.
- **Flying skill:** every five deliveries raises your skill level (up to Lv5), steadily taming storm turbulence.
- **Instruments & cameras:** live airspeed, altitude, gear and skill readouts, plus three camera views on C.
- **Seaplane character:** code-drawn floats, palm-tree island docks, a towed SKY MAIL banner at high combos, and engine smoke when down to your last heart.

## Design Philosophy

Sky Courier explores how much gameplay, visual detail, and atmosphere can fit into a single, dependency-free HTML file.

Rather than relying on external artwork, audio files, or game frameworks, it uses procedural drawing, synthesized sound, and lightweight game mechanics to create a self-contained flight experience.

The result is a compact game that is easy to launch, share, inspect, and play offline.

---

**Open `index.html`, take to the skies, and chase your next PERFECT ring.**

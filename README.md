# DEEP SIGNAL

*An echolocation descent.*

You pilot a blind survey drone through lightless caverns. There is no map and no light — the only way to see is to **sing**: every sonar ping paints the world around you in fading rings. But the things that live down there are blind too, and they hunt by sound. Every ping you send is an invitation.

## How to play

| Input | Action |
|---|---|
| `WASD` / arrow keys | Move |
| `Space` | Sonar ping — your only sight |
| `Click` | Throw a decoy flare (3 per depth) that sings on its own and lures hunters away |
| `Enter` | Start / dive again |

**Goal:** collect every amber energy core on the level. Once you have them all, the violet extraction beacon wakes — reach it to descend. Each depth is procedurally generated, darker, and more crowded. Your score ("signal") persists as best on this browser.

**Survival notes**

- Hunters investigate any sound: your pings, your decoys, even the hum of your thrusters when you move.
- If one gets close while you're moving, it locks on. Stop, or throw a flare.
- Hunters emit faint red clicks when agitated — listen for them.
- The heartbeat you hear is yours. The faster it gets, the closer they are.

Headphones on, lights off.

## Run it

Everything is one dependency-free file. Open `index.html` in any modern browser, or serve it:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Tech

- Single-file HTML5: Canvas 2D rendering + Web Audio API, zero libraries, zero build step.
- Procedural caves via cellular automata with largest-region extraction; exit placed at the farthest walkable point (BFS distance field).
- Sonar reveal uses a per-tile wavefront crossing test with DDA line-of-sight occlusion, so pings never leak through walls.
- All audio is synthesized at runtime (sonar sweeps, feedback-delay cave echo, drone ambience, proximity heartbeat).
- Game feel: interpolated camera, screen shake, particle bursts, slow-motion on death, contextual tutorial hints.

Made for the Browser Game Challenge, 2026.

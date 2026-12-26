# High Noon Reckoning

A 60fps 2-player local Wild West 2D arcade fighting game built in a single self-contained HTML5 Canvas web app (`index.html`) with procedural Web Audio SFX and zero external dependencies.

## Play Locally

Open [`index.html`](./index.html) directly in any modern browser, or serve the directory with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Controls (2-Player Same-Keyboard)

| Action | Player 1 (Left) | Player 2 (Right) |
| :--- | :--- | :--- |
| **Move / Jump / Crouch** | `W` `A` `S` `D` | `Arrow Keys` |
| **Block** | Hold Back (away from opponent) | Hold Back (away from opponent) |
| **Light / Quick Combo** | `T` | `Numpad 1` |
| **Ranged / Reload** | `F` | `Numpad 2` |
| **Heavy / Lasso** | `H` | `Numpad 0` |
| **Deadeye Special (100% Grit)** | `T + F` or `Forward + H` | `Numpad 1 + 2` or `Forward + Numpad 0` |

- `Esc` — Pause / Controls overlay
- `M` — Mute / Unmute audio
- Supports both **2P Local Duel** and **1P vs Outlaw CPU** modes.

## Features

- **4 Playable Articulated Fighters:** Silas Vance (*The Gunslinger*), Elena Morales (*The Outlaw*), Caleb Boone (*The Bounty Hunter*), and Maeve O'Hara (*The Saloon Brawler*) — each with unique silhouettes, animated hats/dusters/ponchos, stats, and Deadeye Specials.
- **3 Animated Stages:** *The Saloon* (with reactive background poker patrons), *The Runaway Train* (parallax desert & canyon trestle bridge), and *High Noon Town Street* (storefronts, swinging signs, rolling tumbleweeds).
- **Procedural Web Audio SFX:** Gunshots, ricochets, knife swooshes, glass shatters, lasso whips, reload clicks, and round bells synthesized live with no external audio files.

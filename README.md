<p align="center">
  <img src="media/logo.png" width="380" alt="Double Trouble">
</p>
<p align="center"><strong>TWO PLAYERS. ONE RIDE.</strong><br>
Independent arcade vehicle combat · Online co-op and 2v2 · 0.1.0-alpha</p>

![Two teammates overlooking the Scrapyard from the central platform](media/scrapyard.png)

## One buggy, two jobs

The driver sees an opening between two shipping containers. The gunner has a clean shot across the yard. Do you take the shortcut or hold the line for another second?

**Double Trouble** is an independently developed multiplayer game about making that call together. Two players share a Renegade Outlaw buggy, a health bar and a score. Each has a separate camera and a different job. In a three-minute match, every enemy vehicle destroyed earns one point.

| Driver | Gunner |
| :--- | :--- |
| [![Driver boosting with the amber shield active](media/driver.png)](media/driver.png) | [![Gunner tracking a rival through an explosion](media/gunner.png)](media/gunner.png) |
| Drift around cover, boost onto ramps and time the shield to absorb incoming fire. | Aim independently of the buggy, fire the RR01 Inferno and call for cover during reloads. |

## From garage to finish line

| Main menu | Multiplayer lobby |
| :--- | :--- |
| [![The Renegade Outlaw in the garage](media/menu.png)](media/menu.png) | [![Four occupied seats on Team Orange and Team Teal](media/lobby.png)](media/lobby.png) |

- **Competitive 2v2** — Join by room code, choose a team and seat, then ready up. The host starts once both crews are complete.
- **Co-op vs AI** — Share a buggy with a friend and take on a computer-controlled rival.
- **Offline** — Learn each seat in Training or handle driving and shooting together in Solo Practice.

[![Team Orange victory with a breakdown of driver and gunner statistics](media/results.png)](media/results.png)

The match report gives both players credit. Drivers can see how much damage their shield absorbed. Gunners can compare accuracy with damage dealt. A rematch keeps the room together.

## Building Double Trouble

**Unity 6 · C# · Universal Render Pipeline (URP) · Netcode for GameObjects · Unity Transport · Unity Relay · Blender**

### From Blender to the Scrapyard

The buggy, rigged Rookie characters and RR01 Inferno were built as separate assets. Steering pivots let the front wheels turn while the driver's hands follow the yoke. The rear platform gives the gunner an independent firing position. A kit of 29 rock formations, industrial structures and props gives the arena recognizable landmarks, from the fuel depot to the workshop.

### Two inputs, one simulation

Unity Relay connects the room. The host runs vehicle physics, resolves hits and tracks shared health and scores. The game assigns each player a seat and routes driving and aiming inputs separately. Each client renders its own camera and role-specific HUD. Synchronized vehicle state drives cosmetic effects such as nitro flames.

### Why the wheels mattered

Across the two scene vehicles, 576 wheel pieces shared just three materials per spin pivot. A build step combines compatible pieces around each pivot, removing **552 renderers** while preserving steering, suspension and editable source models.

## Measured performance

Native macOS player on **Apple M1 Max · Metal · 1920 × 1080 windowed**. Each row represents one uncapped 16-second Solo combat sample after a two-second warm-up. The scripted run included drifting, boosts, shields, shooting, reloads and respawns.

| Preset | Render scale | Average FPS | 1% low FPS | Draw calls/frame |
| :--- | ---: | ---: | ---: | ---: |
| Low | 70% | 514.26 | 233.34 | 1,336 |
| Medium | 85% | 435.79 | 231.74 | 1,472 |
| High | 100% | 314.17 | 147.55 | 1,680 |

On High, the optimization pass reduced draw calls from **2,817 to 1,680** and CPU frame time from **3.72 to 3.18 ms**. GPU time rose slightly from 5.49 to 5.68 ms. These short samples measure rendering throughput on one Mac. Sustained online performance and Windows frame rates remain unverified.

## Alpha status and limitations

- **macOS Apple Silicon** — Standalone gameplay tested. Four-player Relay testing used multiple instances on one Mac.
- **Windows x64** — Release compiled and packaged. Windows gameplay and cross-platform Relay matches still need hardware testing.
- **Online sessions** — The room closes when the host leaves. There is no host migration.
- **Showcase scope** — This repository contains documentation and screenshots only. Game builds, Unity source and editable Blender assets remain private.

## Development credits

I developed Double Trouble independently, directing the game design, visual style and playtesting. I used AI tools, including ChatGPT and Codex, to help implement systems, automate Unity workflows, investigate bugs, run tests and prepare documentation.

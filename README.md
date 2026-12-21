# SENSORY OVERRIDE: ZONE 07

An open-world VR game built in Unreal Engine 5.9 (OpenXR), based on the *SENSORY OVERRIDE* graduation-exhibition concept.

In the megacity of 2050 the Zero-Mobility Act prohibits all private vehicle movement. Every vehicle in Zone 07 sits sealed in a red cage — until you tap a Class-1 Riding License at the State-Sanctioned Dopamine Dispenser and the city switches to **OVERRIDE** for 300 seconds.

![ZONE 07](zone07_preview.png)

## What is in the game

- An 8×8-block night city: elevated highway, neon commercial alley, control tunnel, government finish gate, zone wall
- One bike and three cars you can enter, drive and exit; AI traffic; patrol drones
- 48 NPCs (citizens, officials, enforcers, riders) that walk the sidewalks and talk
- A 9-checkpoint sprint across three sectors with a saved top-5 ranking board

## Download

`SensoryOverrideZone07_2026-12-21.zip` is stored with Git LFS (about 455 MB). Install Git LFS (`git lfs install`) before cloning, or download the file from its page on GitHub.

| Folder in the zip | Contents |
|---|---|
| `PackagedBuild_Win64/` | Packaged Windows build. Run `SensoryOverrideZone07.exe` (start Meta Quest Link first for VR, or add `-nohmd -windowed` for the monitor). |
| `Project/` | The Unreal project: `Config`, `Content/SO` (all original game assets), `Content/Input`, `Content/Python`, `SourceArt`. |
| `BuildScripts/` | Python scripts that generated the meshes, materials, level and Blueprints through the Unreal MCP server, plus test captures. |

Epic's VR Template assets are not included in `Project/Content`. To open the project in the editor, create a new *Virtual Reality* template project in Unreal Engine 5.9 and copy `Characters`, `XRMannequins`, `XRFramework`, `Weapons`, `LevelPrototyping` and `VRSpectator` from its `Content` folder into `Project/Content`. The packaged build runs without that step.

## Controls

| | VR controllers | Keyboard / mouse |
|---|---|---|
| Move / look | Left stick / right stick snap turn | WASD / mouse |
| Interact (tap license, enter, exit, talk) | A or X | E |
| Throttle / brake | Right / left trigger | W / S |
| Steer | Both grips + tilt, or left stick | A / D |
| Reset | B | R |

SHA-256 of the zip: `1f2c8e240041f6f6092aabe2b87bbecb70a95e06e9070fdbdd958fc3ca876489`

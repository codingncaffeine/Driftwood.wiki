# Command-line reference

Run `./Driftwood --help` for the exact reference shipped by the current build. Options below are useful for custom launches, automation and diagnostics; ordinary play needs none of them.

## Opening a world

| Option | Meaning |
| --- | --- |
| `--world <name>` | Open or create the named save. An existing world's saved seed wins over a supplied seed. |
| `--seed <text>` | Use a literal numeric seed or a consistently hashed word seed. Omit it for a random new seed. |
| `--chunks <n>` | Override saved view distance for this run. |
| `--ocean <percent>` | Request the share of sampled surface at or below sea level; the default is 25%. |
| `--width <n>` / `--height <n>` | Set the initial window size. |
| `--time <hour>` | Open at an hour from 0 through 23. |
| `--daylength <seconds>` | Change the full day/night duration for this run. |
| `--vsync` | Synchronize presentation to the display refresh rate. |
| `--mute` | Open no audio device. |
| `--play <seconds>` | Play for a bounded time, then close through the normal save path. |

## Packs, skins and creatures

| Option | Meaning |
| --- | --- |
| `--pack <path>` | Use or install a folder, ZIP, `.mcpack` or `.mcaddon` as a sparse texture-pack override. |
| `--texture-size <n>` | Override the pack's native tile size within card and memory limits. |
| `--skin <png>` | Install and wear a 64×64 or legacy 64×32 skin. |
| `--skin-model classic|slim` | Override arm width when a skin sheet is ambiguous. |
| `--packs` | List the local texture-pack shelf; combine with `--pack` to install and report one. |
| `--pack-report` | With `--pack`, report which Driftwood layers the pack supplied. |
| `--pack-coverage` | With `--pack`, group art for content Driftwood does not currently own. |
| `--pack-matrix <folder>` | Classify every top-level archive in a private compatibility corpus. |
| `--atlas` | With `--pack`, measure the cells in a legacy `terrain.png` atlas. |
| `--creatures [folder]` | Report which optional creature skeletons and pack skins resolve. |
| `--creature-geometry <folder>` | Remember and use a folder of optional creature geometry from an installed copy of the reference client. |

See [[Texture Packs]], [[Skins]], [[Audio and Sound Packs]] and [[Creatures and Spawning]] for behavior and safety details.

## Audits and generated references

| Option | Meaning |
| --- | --- |
| `--version` | Print the exact product version and exit. |
| `--audit` | Generate, light and mesh a world headlessly; print its census and subsystem checks. |
| `--audio-check [pack.zip]` | Decode the embedded fallback or inspect and decode a supplied sound pack. |
| `--magic-check` | Audit progression, spells, effects, pets, rewards, controls and stable persistence. |
| `--magic-reference <folder>` | Generate mechanics-backed handbook pages and JSON registry receipts. |
| `--controller-check` | Load bundled SDL3, verify fallback interop and enumerate attached controllers. |

## Visual and performance instruments

| Option | Meaning |
| --- | --- |
| `--ui-check` | Render every deterministic interface state in a hidden OpenGL window and validate framebuffer pixels without showing or focusing a desktop window. |
| `--shot <folder>` | Capture held-item, camera and sword/shield poses; with `--ui-check`, capture UI states. |
| `--bench [seconds]` | Fly a fixed path after streaming settles and report frame-time behavior. |
| `--uploads <n>` | Limit chunk uploads per frame, including during a benchmark. |
| `--stall <milliseconds>` | With `--bench`, inject a known hitch every 200th frame as a control. |
| `--help` | Print the complete reference and shipped default controls. |

See [[Developer Tools and Architecture]] for why these checks exist and how the release gate combines them.

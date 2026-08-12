# Controls and controller

> These controls apply to Driftwood v0.3.0. Every key and discrete controller action can be rebound in Options.

## Keyboard and mouse

| Input | Action |
| --- | --- |
| W/A/S/D or arrows | Move |
| Space / Ctrl / Shift | Jump / sneak / sprint |
| Hold left / hold right | Mine or attack / place or use |
| E or I | Player inventory |
| B while a container is open | Fold the recipe book in or out |
| M | Open or close the explored-world map |
| R held | Spell cursor; mouse-look freezes, movement remains live |
| Escape | Options |
| F3 / F5 | Walk-or-fly test toggle / camera view |
| Tilde (`) | Fast developer no-clip flight and nearest-Driftstead guide |

In a screen, arrows or W/A/S/D move the selection, Enter confirms, Tab changes sections, and the wheel scrolls long lists. Inventory left-click moves whole stacks; right-click takes half or places one. The map and player/skin previews use direct dragging. On the map, left-click places or moves one saved waypoint and right-click clears it.

Tilde toggles the developer no-clip flight used to inspect distant content. It travels at 64 blocks per second or 256 while Shift is held; Space and Ctrl move vertically, and Alt provides precision movement. Its corner guide shows coordinates and the nearest Driftstead's bearing, distance and target coordinates. Descend to safe space before toggling it off to return the walking body to the camera.

## Controller

Controllers are discovered through SDL3 after the first frame appears and can hot-plug. The shipped magic-ready preset uses shoulders for break/use, triggers for spell banks, right-stick press for shield, and Back for camera view. Exact face labels follow the connected controller.

| Input | Action |
| --- | --- |
| Left / right stick | Move / look |
| South / east face | Jump / sneak |
| West / north face | Swap hands / inventory |
| Right / left shoulder | Break or attack / use or place |
| Hold LT / RT | Prepared spells 1–4 / 5–8 on the face buttons |
| D-pad left / right | Previous / next hotbar slot |
| Hold D-pad up + right stick | Radial hotbar; release to choose |
| Right-stick press | Raise shield |
| Back / Menu | Camera view / options |

While either spell bank is held, D-pad Up/Right/Down/Left commands a pet to Attack/Guard/Follow/Stop; Back chooses Go Away. If both triggers are held, the most recently pressed bank wins. Customized old layouts are preserved instead of silently rearranged.

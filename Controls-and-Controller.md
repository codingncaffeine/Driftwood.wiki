# Controls and controller

> These are the default controls in Driftwood v0.7.1. Every key and controller action can be rebound in Options. The [[Live Registry Reference]] lists the defaults exactly, generated from the game.

## Keyboard and mouse

| Input | Action |
| --- | --- |
| W / A / S / D or arrows | Move |
| Space / Left Ctrl / Left Shift | Jump / sneak / sprint |
| Hold left / hold right mouse | Mine or attack / place or use |
| 1–9 | Hotbar slot |
| V (or Right Ctrl) | Raise shield |
| F | Swap hands |
| E or I | Inventory and journal |
| B in a screen with a recipe book | Fold the recipe book in or out |
| M | Explored-world map |
| Hold R | Spell cursor: mouse-look freezes, movement stays live |
| F5 | Change camera view |
| Escape | Options, and pauses the game |
| F3 | Walk or fly (testing) |
| Tilde (`) | Fast developer no-clip flight and nearest-Driftstead guide |

In a screen, the arrows or W/A/S/D move the selection, Enter chooses, Tab changes tab, and the wheel scrolls long lists. In the inventory, left-click moves whole stacks and right-click takes half or places one. One click on a recipe lays it into the grid, and shift-click makes as many as you can. The journal's pages are tabs down the left of the inventory; when there's no room for their names, for example with the recipe book open, they become icon bookmarks on the panel's edge, and hovering one names it.

**Escape** opens Options and pauses the world. Its last tab, **Menu**, asks whether you're sure, then saves the world and returns to the title menu.

Tilde toggles the developer no-clip flight used to inspect distant content. It flies at 64 blocks per second, or 256 with Shift held; Space and Ctrl move up and down, and Alt gives precise movement. Its corner guide shows coordinates and the nearest Driftstead's bearing, distance and coordinates. Land somewhere safe before turning it off, because the walking body returns to the camera.

## Controller

Controllers are found through SDL3 and can be plugged in at any time. Turn the controller on under **Options → Controller**. The default layout is the genre's familiar console layout, and button labels follow the connected controller.

| Input | Action |
| --- | --- |
| Left / right stick | Move / look |
| Left-stick click / right-stick click | Sprint / sneak (also leaves a boat or the helm) |
| Right trigger | Break or attack |
| Left trigger | Use or place |
| Tap left / right bumper | Previous / next hotbar slot |
| South face (A) | Jump |
| East face (B) | Raise shield |
| West face (X) | Swap hands |
| North face (Y) | Inventory |
| D-pad up | Change camera view |
| Hold d-pad down + right stick | Radial hotbar; release to choose |
| Start | Options |

**Spells:** hold the left bumper and press a face button for prepared spells 1–4, or hold the right bumper for spells 5–8. You can keep moving while you cast. While a bumper is held, d-pad up, right, down and left order your companion to Attack, Guard, Follow and Stop, and View/Back sends it away. If both bumpers are held, the one pressed last wins.

If you were using an older default layout, it updates to this one automatically. A layout you changed yourself is kept as it is.

## Pointer

**Options → Video → Pointer** picks the mouse cursor: the classic graphite arrow, or pixel-art arrows in blue, red, green or purple.

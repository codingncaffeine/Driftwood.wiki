# Saves and recovery

## Managing worlds

The title menu's **Play** opens the world you played most recently. Your other worlds are listed below it, and **All Worlds** shows every save. Choose a world to open its page:

| Row | What it does |
| --- | --- |
| **Play** | Opens the world. Your current world is saved first. |
| **Rename** | Press Enter, type the new name, then press Enter again. The save and its backups move to the new name. A name that is already taken is refused. The world you're playing can be renamed too. |
| **Delete** | Asks "Delete …?" first, with **No, keep it** picked. Yes removes the world and its backups for good. The world you're playing can't be deleted; play another one first. |

**Create New World** asks for a name and an optional seed. Inside a world, **Esc → Menu** saves and returns to the title menu.

## Where saves live

| System | Worlds |
| --- | --- |
| Linux | `~/.local/share/Driftwood/saves` |
| Windows (v0.3.0) | `%APPDATA%\Driftwood\worlds` |

## How saving works

A world save stores its seed and your changes, not a copy of generated terrain. Generated chunks are a pure function of the seed and position, including decoration, so an hour of exploring doesn't copy untouched terrain into the save. Your edits, containers, entities, progression, maps, achievements, boats and other state are recorded. A world remembers which terrain version made it, so updating the game never reshapes an existing world.

Blocks, items, spells and everything else saved by name are written through a per-save palette rather than by internal number. Internal numbers change as content is added; names stop an old item from silently becoming a different one after an update.

Sections are tagged and length-prefixed. A build that doesn't understand a newer section skips it and keeps it, rather than corrupting the rest of the file. Writes go to a temporary file and replace the save in one step, and three rotating backups are kept before each save changes.

A file that can't be read is listed by its file name with the reason, without hiding the healthy worlds beside it.

Even with automatic backups, keep an extra copy of the saves folder before moving a valuable world between versions. If a world stops opening, don't repeatedly rename or overwrite its backups; copy the whole folder first, then see [[Troubleshooting]].

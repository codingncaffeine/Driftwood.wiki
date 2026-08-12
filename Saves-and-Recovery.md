# Saves and recovery

A world save stores its seed and changes, not a second copy of generated terrain. Generated chunks are pure functions of seed and position, including decoration, so an hour of exploration does not copy untouched terrain into the save. Permanent player edits, containers, entities, progression, maps and other authored state are recorded.

Blocks, items, spells and other registry-backed state cross the save boundary by stable name through a per-save palette rather than registration number. Registration order changes as content is added; names prevent an old item from silently becoming a different one after an upgrade.

Sections are tagged and length-prefixed. A build that does not understand a newer section skips and preserves it instead of corrupting the rest of the file. Writes go through a temporary file and atomic replacement, and three rotating backups are copied before the current save changes.

Worlds and their readable/unreadable state appear on the Saves screen. A broken file is reported without hiding healthy worlds beside it. Deletion uses an explicit confirmation state.

Even with automatic backups, keep an extra copy of `%APPDATA%\Driftwood\worlds` before moving a valuable world between versions. If a world stops opening, do not repeatedly rename or overwrite its backups; copy the whole folder first, then use [[Troubleshooting]].

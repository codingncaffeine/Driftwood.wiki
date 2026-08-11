# Saves and recovery

A world save stores its seed and changes, not a second copy of generated terrain. Blocks, items, spells and other registry-backed state cross the save boundary by stable name rather than registration number, so adding content cannot silently turn an old item into a different one.

Sections are tagged and length-prefixed. A build that does not understand a newer section skips and preserves it instead of corrupting the rest of the file. Writes go through a temporary file and atomic replacement, and three rotating backups are copied before the current save changes.

Worlds and their readable/unreadable state appear on the Saves screen. A broken file is reported without hiding healthy worlds beside it. Deletion uses an explicit confirmation state.

For an early pre-alpha upgrade, keep an extra copy of `%APPDATA%\Driftwood\worlds` before moving a valuable world between versions. If a world stops opening, do not repeatedly rename or overwrite its backups; copy the whole folder first, then use [[Troubleshooting]].

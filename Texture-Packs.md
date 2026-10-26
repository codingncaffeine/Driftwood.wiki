# Texture packs

Driftwood draws complete built-in block, item, creature and interface art, then treats an installed pack as a sparse override. A partial pack changes only what it contains; every missing layer retains Driftwood's fallback. Packs are read directly from folders, ZIP files, `.mcpack` files or `.mcaddon` files and are not unpacked into the game directory.

## Pack library and Modrinth

Options → Packs is available before a world opens. **My Packs** searches, sorts and previews the local shelf at `~/.local/share/Driftwood/packs` (on Windows, `%APPDATA%\Driftwood\packs`). **Browse** searches resource packs on Modrinth without an account or API key and shows author, license, supported versions, release choices, dependencies, size, icon and gallery images before an explicit download.

Downloads stream to a bounded temporary file, require an allowed HTTPS host, verify the advertised byte count and SHA-512, inspect the archive, and install or update atomically. Canceling or rejecting an update leaves the existing pack recoverable.

Each inspected archive receives a separate compatibility outcome:

- **DRIFTWOOD VERIFIED** — the standard features used by the archive are supported.
- **WORKS WITH OMISSIONS** — standard content remains usable, but named entries were skipped.
- **REQUIRES EXTERNAL FEATURE** — the pack depends principally on unsupported extensions.
- **INVALID** — the archive cannot be used safely.

Compatibility describes whether Driftwood can read the pack, not whether Driftwood has every block or system the pack paints. Unreadable packs remain visible with their reason instead of silently disappearing from the shelf.

## Supported content

For blocks and items Driftwood resolves standard blockstates, inherited models, texture variables, element faces and UVs, rotations, weighted variants, multipart conditions, legacy item models and current item definitions. Animated textures upload their mip chain as frames change.

Pack layering also covers interface sprites, legacy and modern bitmap fonts, standard `sounds.json`, sun and moon art, rain and snow, and optional normal/height, roughness/specular, metalness/MER and emissive maps. Driftwood's graphite-and-pewter interface has 26 built-in fallback sprites mapped across 55 standard GUI destinations, so a pack may replace selected controls without leaving the rest unfinished.

Legacy `ascii.png` or `font.png` sheets and modern bitmap, space and reference providers may replace the 95 printable ASCII glyphs sparsely. Missing glyphs keep Driftwood's readable font. TTF, Unihex, Unicode shaping and arbitrary mod font providers require a different text renderer and are named as unsupported rather than approximated.

Both of the reference's standard pack layouts are recognized from archive contents rather than the outer extension. Driftwood's own stable names meet foreign pack names in explicit mapping tables, so a compatibility change does not rename saved content.

## Command-line tools

```text
./Driftwood --pack ~/packs/SomePack.zip
./Driftwood --packs
./Driftwood --pack-report --pack ~/packs/SomePack.zip
./Driftwood --pack-coverage --pack ~/packs/SomePack.zip
./Driftwood --pack-matrix ~/packs/corpus
```

`--pack-report` explains which Driftwood layers were replaced. `--pack-coverage` groups pack art for systems Driftwood does not yet have. `--pack-matrix` classifies a private corpus without adding third-party archives to the repository or release. See [[Developer Tools and Architecture]] for the complete tool list.

See [[Audio and Sound Packs]] and [[Skins]] for the other customization shelves.

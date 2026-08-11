# Packs, skins and audio

Texture packs are sparse overrides. Driftwood retains its own art for anything a pack does not carry and reads folders, ZIPs and packaged Java/Bedrock-style layouts without unpacking them. The Packs screen keeps a local shelf, can search verified Modrinth metadata, and shows compatibility, coverage, author, license, size and dependencies before an explicit download or update.

Pack support includes block/item textures, many model and blockstate forms, animated textures, interface sprites, bitmap fonts, sky/weather images, standard sound mappings and optional normal/material/emissive companions. Unsupported extensions are named rather than guessed. Downloads stream to bounded temporary files, verify size and SHA-512, inspect paths and install atomically.

The Skins screen keeps a local `%APPDATA%\Driftwood\skins` shelf and previews classic or slim arms on the live layered player model. Community/provider images remain previews until explicitly downloaded and used. Driftwood's own skin remains the fallback.

The Audio screen imports local sound packs or browses Modrinth. Archives keep the author's license and are not redistributed by Driftwood. Sparse semantic layering lets a partial pack replace only what it owns. Development v0.0.5 embeds deterministic original fallback audio for progression, every spell and portal event, commands, and identity-specific movement/idle/combat states for all four pets.

See the repository README for command-line coverage and pack-audit tools.

# Audio and sound packs

Driftwood includes an offline fallback for its owned recordings plus deterministic progression, spell, portal and companion cues. Texture or sound packs can fill world, action and ambience events. Audio layers are sparse: a pack replaces only the events it contains, while every other event falls through to the next layer.

Priority runs from embedded Driftwood fallbacks, through standard sounds in the active texture pack, to the pack explicitly selected on the Audio screen. A malformed or undecodable high-priority clip falls through for that event instead of muting every sound below it.

## Shelf and Modrinth browser

The Audio screen imports a local resource-pack ZIP or searches Modrinth audio resource packs without an account or API key. Results show author, license, download count and archive size before **Download & Use**. The open-source filter is optional; All Rights Reserved projects remain visibly labeled and keep the author's license.

Driftwood does not bundle, relicense or copy downloaded packs into its own release. The unmodified archive and attribution record stay under `~/.local/share/Driftwood/sound-packs` (on Windows, `%APPDATA%\Driftwood\sound-packs`). Activating, removing or replacing a pack rebuilds the audio layer immediately.

Downloads stream to a temporary file, verify the HTTPS host, byte count and SHA-512, reject unsafe paths, and install atomically. Safety limits include a 2 GiB archive ceiling, at most 8,192 sound files and definitions, 32 MiB per clip and 512 MiB of expanded audio.

If an installed pack appears silent, first confirm it is selected and check Mute and volume. Partial coverage is expected and valid.

## Checking a pack

```text
./Driftwood --audio-check
./Driftwood --audio-check ~/packs/SomeSoundPack.zip
```

Without a path, the command decodes the embedded fallback. With a pack, it inspects and decodes the sound events Driftwood can resolve from that archive. See [[Troubleshooting]] for common shelf problems and [[Developer Tools and Architecture]] for release checks.

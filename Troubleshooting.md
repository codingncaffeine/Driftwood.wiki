# Troubleshooting

## The game does not open

- **Linux:** extract the tarball fully and run `./Driftwood` from the extracted folder, or install the `.deb` or the AUR package. It needs glibc 2.35 or newer and an OpenGL 3.3 driver, under Wayland or X11.
- **Windows (v0.3.0):** extract the ZIP before launching; don't run the executable from inside the archive. It is not code-signed, so Windows may warn about it.
- Close a running copy before replacing or rebuilding it.
- If startup names an optional visual feature that failed to allocate, turn that feature off under Options → Video; the direct renderer remains available.

## A texture or sound pack does not work

- Check that the pack is selected on the Packs or Audio screen, not only downloaded.
- Read the compatibility notes and any feature the screen names as unsupported.
- Check Mute and volume before blaming an audio pack.
- Partial packs are fine: anything a pack doesn't include falls through to the next layer.
- Remove and reinstall only through the shelf, so the verified archive and its attribution record stay in agreement.

## A world will not load

Copy the saves folder before changing anything: `~/.local/share/Driftwood/saves` on Linux, `%APPDATA%\Driftwood\worlds` on Windows. The title menu's All Worlds list names an unreadable file and the reason, while keeping your healthy worlds. Three rotating backups sit beside each save; keep all of them while you try to recover. See [[Saves and Recovery]].

## Controls changed after an update

An untouched old default layout moves to the current default automatically. In v0.7.1 that's the controller layout with attack and use on the triggers and the hotbar on the bumpers. A layout you changed yourself is kept, and only receives actions that are new and unused. Check the Controls or Controller tab, and see [[Controls and Controller]].

## Reporting a reproducible fault

Include the Driftwood version, the world name or seed, what you expected, what happened, and the smallest sequence that repeats it. `./Driftwood --version`, `--audit --seed <seed>`, `--magic-check`, `--audio-check` and `--ui-check` give useful pass/fail reports. Setting `DRIFTWOOD_TRACE=1` prints the full details of a crash.

# Troubleshooting

## The game does not open

- Extract the release ZIP before launching; do not run the executable from inside the archive.
- Driftwood is currently published for Windows x64 and is not code-signed.
- Close an already running `Driftwood.exe` before replacing or rebuilding it.
- If startup names an optional visual allocation failure, disable the named feature in Options → Video; the direct renderer remains available.

## A texture or sound pack does not work

- Confirm the intended pack is selected on the Packs or Audio screen, not merely present in Downloads.
- Read the compatibility/outcome and any named unsupported feature.
- Check Mute and volume before diagnosing an audio archive.
- Partial packs are valid: missing entries deliberately fall through to the next layer.
- Remove and reinstall only through the shelf so the verified archive and attribution sidecar remain in agreement.

## A world will not load

Copy `%APPDATA%\Driftwood\worlds` before changing anything. The Saves screen should report an unreadable file while retaining healthy worlds. Three rotating backups sit with the save; preserve all of them before attempting recovery.

## Controls changed after an update

Open the Controls or Controller tab. Exact old default controller layouts may migrate atomically to the spell-ready preset in development v0.0.5, while any customized layout is preserved and only receives genuinely unused new actions.

## Reporting a reproducible fault

Include the Driftwood version, world name or seed, what was expected, what occurred, and the smallest repeatable sequence. `Driftwood.exe --version`, `--audit --seed <seed>`, `--magic-check`, `--audio-check`, and `--ui-check` produce useful non-zero pass/fail receipts for development builds.

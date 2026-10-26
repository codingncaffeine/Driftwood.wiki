# Skins

The Skins screen keeps a per-user shelf at `~/.local/share/Driftwood/skins` (on Windows, `%APPDATA%\Driftwood\skins`). It accepts standard 64×64 PNG skins and older 64×32 sheets, with classic or slim arms remembered for each installed skin. Driftwood's own painted skin remains the fallback if a selected file is missing or invalid.

**My Skins** previews the real layered player model with idle pose, outer skin layers, armor and both held items. Drag the model or use its controls to rotate it. Choosing a skin updates the inventory figure and world player immediately.

**Community** browses MineSkin's recent public feed, while **From Player** resolves a username or UUID through mcskin.me. Both are keyless HTTPS providers. Remote images remain previews until **Download & Use** is selected; then the PNG passes the same dimension, byte-limit and collision-safe shelf checks as a local import. Provider failures never remove local skins.

The command-line form uses the same shelf:

```text
./Driftwood --skin ~/skins/somebody.png
./Driftwood --skin ~/skins/somebody.png --skin-model classic
```

No community skin is bundled with Driftwood. See [[Packs, Skins and Audio]] for the customization overview.

# Developer tools and architecture

Driftwood separates deterministic simulation from presentation:

```text
src/Driftwood.Core     world storage and generation, meshing, lighting, physics,
                       blocks, items, recipes, saves, creatures and progression
src/Driftwood.Client   window and OpenGL rendering, input, interface and audio
tools/IconForge        derives committed icons and compact atlases from source art
```

Core has no graphics API dependency, which lets world generation, saves, combat, particles, controls and progression run headlessly at fixed time steps. Runtime packages include Silk.NET and SDL3-CS with the SDL3 Windows runtime. Driftwood supplies its own PNG, WAV and Ogg Vorbis decoders.

## Build and package

The source build requires the .NET 11 SDK:

```text
build-release.bat
dotnet build Driftwood.sln -c Release
```

`publish-release.bat` builds Release, publishes one self-contained Windows x64 executable, verifies its GUI identity and bundled native dependencies, runs every release gate, then creates a versioned ZIP and SHA-256 file under `artifacts`. Run it once after a complete change batch, immediately before publishing that batch.

## World and subsystem checks

```text
Driftwood.exe --version
Driftwood.exe --audit --seed driftwood --chunks 12
Driftwood.exe --audio-check [sound-pack.zip]
Driftwood.exe --magic-check
Driftwood.exe --controller-check
Driftwood.exe --magic-reference <wiki-folder>
```

`--audit` generates, lights and meshes a world without opening a window. It reports terrain, biome and block censuses, performance measurements and checks for generation, lighting, fluids, recipes, saves, entities, interactions, packs and other systems. Checks prefer relationships—such as ore rarity ordering—over an absolute number that a broken world could accidentally satisfy. New checks are control-tested against deliberately broken builds where practical.

`--magic-reference` writes the mechanics-backed wiki pages plus `game-reference.json` and `magic-reference.json`, keeping public spell values, registry counts and controls synchronized with the live definitions.

## Visual and performance checks

```text
Driftwood.exe --ui-check
Driftwood.exe --ui-check --shot C:\captures\ui
Driftwood.exe --shot C:\captures\held-items
Driftwood.exe --bench
Driftwood.exe --bench 60 --vsync
Driftwood.exe --bench --uploads 1
Driftwood.exe --bench --stall 20
```

The simulation audit cannot prove pixels reach the framebuffer. `--ui-check` renders every deterministic interface state through the real OpenGL path in a hidden window and reads its pixels back; it never appears on the desktop or takes focus. The release gate runs it at 1×, 2× and 3× UI scales. `--shot` captures held-item, camera and sword/shield poses for visual review. Combining it with `--ui-check` writes the hidden UI states too.

`--bench` waits for streaming to settle and flies a fixed path while reporting frame-time behavior. `--uploads` constrains chunk uploads. `--stall` injects a known hitch so the benchmark can prove its wall-clock gates see it; frame percentiles alone can hide a small number of expensive frames on a very fast machine.

## Pack and art diagnostics

```text
Driftwood.exe --packs
Driftwood.exe --pack-report --pack C:\packs\SomePack.zip
Driftwood.exe --pack-coverage --pack C:\packs\SomePack.zip
Driftwood.exe --pack-matrix C:\packs\corpus
Driftwood.exe --atlas --pack C:\packs\LegacyPack.zip
Driftwood.exe --creatures [geometry-folder] --pack C:\packs\SomePack.zip
```

These commands distinguish “the pack is active,” “the pack paints content Driftwood lacks,” and “the archive relies on an unsupported feature.” Private third-party test archives remain outside the repository.

The regular game accepts `--help` for its exact shipped reference; the organized handbook version is [[Command Line Reference]]. Player controls live in [[Controls and Controller]], pack usage in [[Texture Packs]], and recovery advice in [[Troubleshooting]].

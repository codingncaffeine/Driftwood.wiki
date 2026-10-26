# Developer tools and architecture

Driftwood separates deterministic simulation from presentation:

```text
src/Driftwood.Core     world storage and generation, meshing, lighting, physics,
                       blocks, items, recipes, saves, creatures and progression
src/Driftwood.Client   window and OpenGL rendering, input, interface and audio
tools/IconForge        derives committed icons and compact atlases from source art
```

Core has no graphics API dependency, which lets world generation, saves, combat, particles, controls and progression run headlessly at fixed time steps. Runtime packages include Silk.NET and SDL3-CS with the SDL3 runtime. Driftwood supplies its own PNG, WAV and Ogg Vorbis decoders.

## Build and package

The source build requires the .NET 11 SDK:

```text
./build-release.sh            (build-release.bat on Windows)
dotnet build Driftwood.sln -c Release
```

`./publish-release.sh` builds Release, publishes a self-contained linux-x64 build with its native libraries beside it, and runs every release gate on that exact build: version identity, offline audio, magic, controller interop, the full world audit, and the interface check at three window sizes. It then packages the versioned tarball and its SHA-256 file under `artifacts`. Its SDL3 is built on an Ubuntu 22.04 baseline so the release runs on glibc 2.35. `packaging/deb/build-deb.sh` turns that tested tarball into the Debian/Ubuntu package, and `packaging/aur/update-aur.sh` publishes the same version to the AUR once the GitHub release is live. On Windows, `publish-release.bat` does the equivalent for the win-x64 ZIP. Run a publish once after a complete batch of changes, immediately before releasing it.

## World and subsystem checks

```text
./Driftwood --version
./Driftwood --audit --seed driftwood --chunks 12
./Driftwood --audio-check [sound-pack.zip]
./Driftwood --magic-check
./Driftwood --controller-check
./Driftwood --magic-reference <wiki-folder>
```

`--audit` generates, lights and meshes a world without opening a window. It reports terrain, biome and block censuses, performance measurements and checks for generation, lighting, fluids, recipes, saves, entities, interactions, packs and other systems. Checks prefer relationships—such as ore rarity ordering—over an absolute number that a broken world could accidentally satisfy. New checks are control-tested against deliberately broken builds where practical.

`--magic-reference` writes the generated wiki pages — the spell pages, the [[Live Registry Reference]] and the [[Recipe List]] — plus `game-reference.json` and `magic-reference.json`, keeping spell values, registry counts, controls and every recipe in step with the game. `--magic-check` regenerates them into a scratch folder and checks them against the game. Rerun `--magic-reference` into the wiki before each release so the published pages match.

## Visual and performance checks

```text
./Driftwood --ui-check
./Driftwood --ui-check --shot ~/captures/ui
./Driftwood --shot ~/captures/held-items
./Driftwood --bench
./Driftwood --bench 60 --vsync
./Driftwood --bench --uploads 1
./Driftwood --bench --stall 20
```

The simulation audit cannot prove pixels reach the framebuffer. `--ui-check` renders every deterministic interface state through the real OpenGL path in a hidden window and reads its pixels back; it never appears on the desktop or takes focus. The release gate runs it at 1×, 2× and 3× UI scales. `--shot` captures held-item, camera and sword/shield poses for visual review. Combining it with `--ui-check` writes the hidden UI states too.

`--bench` waits for streaming to settle and flies a fixed path while reporting frame-time behavior. `--uploads` constrains chunk uploads. `--stall` injects a known hitch so the benchmark can prove its wall-clock gates see it; frame percentiles alone can hide a small number of expensive frames on a very fast machine.

## Pack and art diagnostics

```text
./Driftwood --packs
./Driftwood --pack-report --pack ~/packs/SomePack.zip
./Driftwood --pack-coverage --pack ~/packs/SomePack.zip
./Driftwood --pack-matrix ~/packs/corpus
./Driftwood --atlas --pack ~/packs/LegacyPack.zip
./Driftwood --creatures [geometry-folder] --pack ~/packs/SomePack.zip
```

These commands distinguish “the pack is active,” “the pack paints content Driftwood lacks,” and “the archive relies on an unsupported feature.” Private third-party test archives remain outside the repository.

The regular game accepts `--help` for its exact shipped reference; the organized handbook version is [[Command Line Reference]]. Player controls live in [[Controls and Controller]], pack usage in [[Texture Packs]], and recovery advice in [[Troubleshooting]].

# Graphics and effects

Driftwood uses an OpenGL 3.3 renderer with a checked HDR path. Three stabilized sunlight-shadow cascades give nearby terrain more detail than the horizon, filtered shadow edges soften the grid, and depth-derived ambient occlusion adds contact around blocks and models.

The final image supports depth-occluded sun shafts, exposure, restrained half-resolution bloom and neighborhood-clamped temporal antialiasing. The Video screen exposes shadows, ambient occlusion, material maps, water optics, weather, sun shafts, HDR/bloom and TAA separately. **HDR intensity** adjusts exposure, color strength and bloom together. If an optional framebuffer or shadow allocation fails, startup names it and returns to the direct renderer rather than refusing to open.

## Water, weather and pack materials

Water reads the opaque color and depth captured immediately before its pass. Shallow shores refract gently, depth absorbs color, and bounded screen-space reflections use visible terrain or fall back to the horizon without recursively sampling water.

Texture packs may supply normal or height maps, roughness or specular maps, metalness or combined metal/emissive/roughness maps, and emissive companions. Missing material layers receive neutral fallbacks. Standard pack paths may also replace the sun, moon, rain and snow; multi-phase moon sheets are cropped to one phase instead of squeezed into a disc. Clear, rain and snow intervals are seeded and transition rather than switching instantly.

## Particles and interaction feedback

One fixed 4,096-particle pool carries physical debris and semantic effects without growing during play. Mining and breaking crop the actual material texture, so stone produces stone fragments and wood produces wood fragments. Placing, tilling, planting, harvesting, brushing, buckets, pickups, creature hits, feeding, shearing, bonemeal, composting and metalworking add small feedback only after the action succeeds.

Pack-aware spark, soft-mote, broken-rune, heart and bubble shapes compose sprays, spheres, rings, trails and columns. Their emission is based on elapsed simulation time rather than frames, so an effect does not become denser on a faster machine.

All 19 spells use semantic cast, travel, impact, sustain and end events. Heals, drains, shields, binds, summons and elemental attacks therefore share one visual language without duplicating spell logic inside the renderer. Gateway Rift is a floating elliptical vortex with a breathing rim, counter-rotating swirls, inward motes and a dark depth core.

## Fire and smoke

Torches, campfires and burning bodies show flame; furnaces emit smoke without exposing an open fire; cold stormglass light shows neither. Each block describes its own flame and smoke proportions. Fire contributes colored block light, while smoke expands as it fades. Emission is a rate rather than a per-frame count, keeping the same fire stable across frame rates.

## First-person and interface presentation

The sword rests diagonally in the lower-right while a shield sits low and far left. Raising the shield moves it upright toward the crosshair without merging it into the weapon. The inventory and Skins screen use the same layered player model, including classic/slim arms, armor and both held items.

See [[Packs, Skins and Audio]] for the customization overview and [[Developer Tools and Architecture]] for visual test commands.

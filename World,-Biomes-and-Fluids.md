# World, biomes and fluids

Every world is a deterministic seed plus player changes. Terrain is 384 blocks tall, with sea level at y 62 and most vertical room below it. The ordinary underground gives way to deepstone, the Hollows and finally the lava-rich Emberdeep.

Thirteen named biomes are classified from temperature, moisture, terrain and coast conditions. Meadows, woods, shores, dunes, marshes, snowfields, tundra, cherry groves, highlands, seas and related transitions affect surface material, plants, decoration and weather. Caves, seams, boulders, fallen logs and ruins are generated consistently across chunk borders.

Water and lava flow downward and decay sideways. A generated lake, river or ocean with enough connected source cells acts as a reservoir: excavating a directly connected hole lets the large body fill it to the body's level. Player-built puddles remain ordinary finite flow. Removing a feed drains derived fluid, and flowing cells are recomputed rather than written into the save.

Water depth, refraction and bounded screen-space reflections share the opaque scene captured immediately before water. Rain and snow use seeded intervals and pack-aware sprites. The video screen exposes shadows, ambient occlusion, material maps, water optics, weather, sun shafts, HDR/bloom intensity and temporal anti-aliasing separately.

New-world placement searches tree-free support for the player, settlement residents, animals and hostiles. A canopy or log is not valid spawn ground.

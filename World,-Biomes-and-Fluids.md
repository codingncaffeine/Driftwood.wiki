# World, biomes and fluids

Every world is a deterministic seed plus player changes. Terrain is 384 blocks tall, from y −256 to 127, with sea level at y 62 and 318 blocks below it. The ordinary underground gives way to deepstone, the Hollows and finally the lava-rich Emberdeep. Surface streaming follows the terrain while a smaller volume follows the player underground, so descending does not keep entire unseen columns loaded.

Thirteen named biomes are classified from temperature, moisture, terrain and coast conditions. Meadows, woods, shores, dunes, marshes, snowfields, tundra, cherry groves, highlands, seas and related transitions affect surface material, plants, decoration and weather. Caves, seams, boulders, fallen logs and ruins are generated consistently across chunk borders.

Water and lava flow downward and decay sideways. A generated lake, river or ocean with enough connected source cells acts as a reservoir: excavating a directly connected hole lets the large body fill it to the body's level. Player-built puddles remain ordinary finite flow. Removing a feed drains derived fluid, and flowing cells are recomputed rather than written into the save.

## Depth and materials

| Band | Character |
| --- | --- |
| y 62–127 | Surface, sea, weather and sky |
| y 0–61 | Caves with coal, copper and iron |
| y −64–−1 | Deepstone, gold, stormglass and azurite |
| y −160–−65 | Hollows where lava first becomes common |
| y −256–−161 | Emberdeep and the permanent molten floor |

Ground includes grass, dirt, sand, gravel, clay, snow and sandstone. Stone gives way to deepstone and coralstone, driftstone and saltstone intrusions. Ore is placed in connected seams inside its own depth bands rather than as unrelated specks; the world audit checks both those bands and the intended rarity ordering.

## Fluid rules

Ordinary flow keeps full strength downward and weakens sideways. A cell that can fall does not also feed sideways, which keeps a channel from spreading into a flat disc while it is still dropping. Natural-reservoir water records an upstream parent and increasing depth away from the generated body, so removing or blocking the connection drains only the water derived from that feed.

Flowing fluid is not saved as thousands of temporary cells. It is reconstructed from the seed, permanent sources and player-edited solids. A lava source quenched into a permanent block is a terrain change and is saved normally.

The dependency graph is deliberately one-way. Ordinary sideways flow is always weaker than its source, downward flow always decreases in height, and reservoir flow always increases its recorded distance from the natural body. A derived cell therefore cannot support its own ancestor. Cutting a feed and resolving affected cells reaches one stable answer regardless of chunk or update order.

Bulk lava generated in caves and the Emberdeep is placed at rest as part of the seed, just as an ocean is. Only lava released by a changed source needs the live flow and relighting systems.

Visual water behavior is documented in [[Graphics and Effects]].

New-world placement searches tree-free support for the player, settlement residents, animals and hostiles. A canopy or log is not valid spawn ground.

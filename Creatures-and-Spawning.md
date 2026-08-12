# Creatures and spawning

Driftwood ships with its own creature shapes and procedural paintings, so animals and enemies remain complete without a texture pack. Each creature is assembled from a table of boxes and a palette; markings are evaluated across the model's surface so they wrap around seams instead of stopping at every box edge. Compatible pack skins and optional Bedrock geometry may replace individual parts while missing pieces retain Driftwood's fallback.

Passive animals, young animals, wild hostiles, summoned companions and authored encounter creatures have distinct identities. Young animals drop no loot, XP or coins. Summoned skeletons, zombies and wolves never inherit their wild counterpart's drops or spawn receipts. See [[Farming and Animals]] and [[Companions and Commands]].

## Where creatures appear

Spawning asks both how dark a position is and whether daylight can reach it. This keeps a cave valid at noon while preventing an open meadow at midnight from being mistaken for a cave. Hostile attempts are spaced roughly five to fourteen seconds apart, place at most two creatures, taper off as the local population fills and begin far enough away to approach through the world instead of appearing at the player's feet. Sunlight burns vulnerable undead after dawn.

Every spawn also needs loaded, standable, tree-free support and enough headroom. Leaves and logs may still collide with a body, but neither is accepted as the starting floor for the player, residents, animals or enemies. Driftstead residents revalidate old saved positions before resuming their schedules.

## Art and texture-pack compatibility

Built-in skeleton layouts follow familiar entity texture nets where practical, allowing compatible packs to repaint creatures. Driftwood keeps its own art for anything the pack does not carry. The `--creatures` and `--creature-geometry` developer tools report which optional skeletons and skins were resolved; details are in [[Developer Tools and Architecture]].

Combat behavior, projectiles and attributes are covered by [[Combat, Equipment and Projectiles]].

# Creatures and spawning

Driftwood ships with its own creature shapes and procedural paintings, so animals and enemies are complete without a texture pack. Each creature is built from a table of boxes and a palette, and its markings wrap around the model instead of stopping at every box edge. Compatible pack skins, and optional geometry from an installed copy of the reference client, can replace individual parts; anything missing keeps Driftwood's own art.

## Who lives here

| Family | Creatures |
| --- | --- |
| Animals | Cow, pig, sheep, chicken, rabbit, wolf, fox, cat, bee |
| Water and caves | Squid, bat |
| Overworld hostiles | Zombie, husk, drowned, zombie villager, skeleton, stray, bogged, spider, cave spider, crawler, farwalker, witch, slime, silverfish, phantom |
| The Deepwatch | Guardian, elder guardian |
| The Emberdeep | Cinderwisp, ashwail, ember slime, charred skeleton |
| Bosses | The Core Wyrm, the Ashwraith |
| Driftstead residents | Shorewright, forager, waykeeper, lorekeeper |
| Encounters | Storm sentinel, starwarden |

The [[Live Registry Reference]] carries the exact list, generated from the game. Each creature has its own width, so a cow or a spider doesn't sink into the wall it walks along. Wolves and bees remember being struck, and their packmates nearby join in. Bees keep to their nest or hive: see [[Farming and Animals]].

Passive animals, young animals, wild hostiles, summoned companions and encounter creatures have distinct identities. Young animals drop no loot, XP or coins. Summoned skeletons, zombies and wolves never inherit their wild counterpart's drops or spawn receipts. See [[Companions and Commands]].

## Where creatures appear

Spawning asks both how dark a spot is and whether daylight can reach it, so a cave is valid at noon while an open meadow at midnight is not mistaken for a cave. Hostile spawns come every five to fourteen seconds, place at most two creatures, taper off as the area fills, and start far enough away to approach through the world instead of appearing at your feet. Sunlight burns vulnerable undead after dawn.

The Emberdeep spawns by its own rule: lava light doesn't keep its monsters away, only open sky does. Emberholds favour charred skeletons and cinderwisps, and their cinder cages keep cinderwisps about until broken. Guardians swim only the Deepwatch's halls. See [[The Emberdeep and the Core]] and [[Exploration and Trading]].

Every spawn needs loaded, standable, tree-free ground and enough headroom. Driftstead residents recheck old saved positions before resuming their schedules.

## Art and texture-pack compatibility

Built-in creature layouts follow familiar entity texture layouts where practical, so compatible packs can repaint creatures. Driftwood keeps its own art for anything a pack doesn't carry. The `--creatures` and `--creature-geometry` developer tools report which optional skeletons and skins were found; details are in [[Developer Tools and Architecture]].

Combat behaviour, projectiles and attributes are covered by [[Combat, Equipment and Projectiles]].

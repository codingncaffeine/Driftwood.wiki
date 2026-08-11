# Combat, equipment and projectiles

Melee attacks use reach, line of sight, a visible swing and an attack-ready cooldown. Swords are damage tools; armour pieces occupy head, chest, legs and feet; the offhand accepts a shield or another useful item. The character preview shows the actual worn armour and both held items.

Shields protect from the facing direction, reduce a material-specific share of an incoming blow and lose durability. In first person the sword remains low-right and the resting shield far-left; raising the shield brings it upright without crowding the weapon.

Bows and thrown items use a fixed authoritative projectile pool. Collision chooses the nearest valid world or creature hit, retains the owner and cannot allocate without bound. Fire Bolt joins this same delivery core in development v0.0.5; instant spells do not create fake projectiles.

Hostile creatures may use melee, explosions, blinking or other authored behavior. Blastcasks carve breakable blocks, chain into nearby casks and hurt bodies by distance while water and unbreakable material resist carving.

Development v0.0.5 adds Might, Finesse, Insight and Resolve plus derived health, Focus, armour, weapon damage, Spell Potency, critical chance and haste. The character sheet and combat consume the same snapshot. See [[Progression and Statistics]] and [[Spell Effects]].

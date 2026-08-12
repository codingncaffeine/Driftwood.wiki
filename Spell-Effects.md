<!-- Generated from Driftwood Core 0.3.0; edit mechanics in SpellCatalogue.cs. -->
> **Release reference — Driftwood v0.3.0.** Values below are generated from the live game registry.

# Spell effects

Burning, healing over time, Root, Fear, Leech, Snare, and Holy Shield use one authoritative effect service. Each effect records its kind, target, source player, rank snapshot, magnitude, remaining simulation time, tick cadence, faction and dispel family.

Refresh and stacking are deterministic. Holy Shield absorbs its recorded amount. Root immobilizes and may break from meaningful damage; Snare slows without immobilizing; Fear suspends an ordinary attack while the target retreats. Draw Lifeforce channels direct damage and Leech ticks damage over time. Either drain heals its caster only for damage the target actually accepted—immune, dead, or cleared targets cannot create healing.

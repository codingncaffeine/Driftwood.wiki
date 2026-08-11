<!-- Generated from Driftwood Core 0.0.5; edit mechanics in SpellCatalogue.cs. -->
> **Development reference — Driftwood 0.0.5.** Values below are generated from the live game registry.

# Gold and the Lorekeeper

Coin value is stored per stable player identity as a signed 64-bit total in the smallest denomination: 100 copper is one silver and 100 silver is one gold. Coin pickups settle directly into the wallet; physical `gold_ingot` remains a crafting material.

Sable, the Lorekeeper in a Driftstead, shows all 19 spells to a fresh level-one character. Gold and already-learned state are the only ordinary purchase checks. A successful purchase debits once and permanently records the spell's stable name. Spell ranks advance with character level at no further cost.

P14 trade tokens remain the distinct currency for the three ordinary resident professions. They do not buy spells and are not silently converted into gold.

The first generated chest at each authored site also offers one personal gear cache. Buried Galleries and Driftsteads use Rank-I materials, Tidewrecks Rank II, Storm Vaults Rank III, and the Starfall Crown Rank IV. The item is deterministic, cannot be rerolled, and waits if the player's inventory is full.

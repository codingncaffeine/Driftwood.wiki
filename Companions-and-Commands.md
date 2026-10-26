<!-- Generated from Driftwood Core 0.7.1; edit mechanics in SpellCatalogue.cs. -->
> **Release reference — Driftwood v0.7.1.** Values below are generated from the live game registry.

# Companions and commands

Summon Bones, Animate Zombie, Spirit Wolf, and Earth Elemental share one commanded-companion slot per player. A successful summon replaces the previous pet only after the new summon is accepted. Failed or interrupted summons leave the current pet intact. Wild versions never share pet drops, XP, coins, or spawn receipts.

| Companion | Role | Rank I health | Rank IV health | Rank I damage | Rank IV damage |
| --- | --- | ---: | ---: | ---: | ---: |
| Bones | Striker | 20 | 44 | 4 | 11 |
| Hollow | Guard | 28 | 64 | 3 | 9 |
| Spirit Wolf | Pursuer | 22 | 49 | 4 | 12 |
| Earth Elemental | Defender | 32 | 74 | 3 | 10 |

- **Attack** engages the legal hostile under the owner's crosshair.
- **Guard** anchors here, engages nearby hostiles, then returns until its owner breaks the catch-up leash.
- **Follow** clears guard/stay and trails the owner at about 4 blocks rather than crowding their feet.
- **Stay** clears the target and waits passively. This is the only order that disables owner catch-up.
- **Go Away** dismisses the pet without corpse, loot, coins, or XP.

The non-modal panel shows portrait, name, role, Rank I–IV, exact health bar and numbers, and current command. Earth Elemental is an original irregular stone biped about half player height; Spirit Wolf has a black-and-grey coat and bright blue eyes.

Hold the spell cursor and right-click the companion panel for its lock option. Drag its decorated title strip while unlocked; trying while locked opens that option instead of failing silently. Its bounded position is remembered. Guard and Follow automatically engage nearby hostiles, and a companion close to an incoming melee blow can intercept it. Unless told to Stay, a pet more than 12 blocks from its owner teleports to loaded, standable space beside them; the leash measures vertical cave separation as well as horizontal distance.

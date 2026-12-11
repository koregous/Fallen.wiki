# Frostling

> **Form id:** `frostling` · **Status:** In the plugin

*Identity:* skate around, chill enemies until they freeze, then shatter them. *Dialog †:* "Frostling: chill and freeze, then shatter. Skate on snow and ice. Fire hurts more."

**Frostborn (passive).** While it snows on you (cold biome, open sky) or you stand in your own Winter Storm: immune to every negative effect, existing ones cleansed (checked every 0.25 s). *Price:* every fire source (fire, lava, magma, blaze and ghast fire) deals 1.5x damage (set 2.0 in config for the harsh version). **Skater:** faster on snow, snow layers, ice and your own frost trail (speed boost by tier). Sprinting on the ground lays a frost trail (4 s, particles only, no blocks); enemies standing on it are slowed and get a Chill stack every second, so skating circles around a mob chills it. The boost is read before the trail is laid, so a straight sprint over bare ground is not boosted by its own trail.

**Frostblade (slot 4).** 6 damage, 1.6 attack speed. *Tiers:* T1 hits apply Slowness I. T2 +2 damage. T3 Slowness II, longer. Every **full-charge** hit adds a Chill stack.

**Chill.** Stacks fade 4 s after the last one; at 4 stacks the enemy freezes for 1.6 s (bosses are only slowed, but can still be shattered). A thawed or shattered enemy cannot be chilled again for a few seconds. All numbers in `chill:` config section.

**1 Icedust (Dust Burst).** Plant your feet for 0.3 s, then exhale a cone of frost dust, 6.5 blocks, 100 degrees: 8 damage (+50% on enemies that already have Slowness), Slowness II for 3 s, a small push and 1 Chill stack (2 from tier 1). Cooldown 6 s. Needs line of sight. *2A:* 50% farther. *2B:* Hoarfrost, +1 stack on already chilled enemies. *T3 Skate:* you slide forward while you cast instead of planting.

**2 Cold Snap (shatter).** Gather the cold for 0.8 s (0.6 s from tier 1): you are slowed (Slowness III, the FOV pinch is the zoom-in feel), a ring closes in on you and enemies inside it are slowed harder as the pulse nears. More than 6 damage taken while gathering fizzles it (half the cooldown back). In snow the ring is 25% bigger. Then the pulse: **frozen enemies shatter** for big burst damage; everything else takes light damage, a Chill stack and a slow. The cooldown starts at the pulse. *2A:* bigger shatter. *2B:* Creeping Frost, a shatter spreads 2 Chill stacks to enemies near it. *T3:* each shattered enemy refunds cooldown.

**3 Winter Storm (ultimate).** Needs full Frenzy, spends it all (each stack adds 0.5 s). A storm follows you, slows and chills every enemy inside, and counts as snow weather for you, so Frostborn immunity is on while it lasts.

**Frenzy.** Builds from full-charge hits, kills, freezing an enemy and shatters. Adds damage to Icedust and the shatter.

**Weak to:** fire, being fought in warm biomes where the passive doesn't trigger.

---

[← Fiend](Fiend) · [All forms](Home) · [Wraith →](Wraith)

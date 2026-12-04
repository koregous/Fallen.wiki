# Fiend

> **Form id:** `fiend` · **Status:** In the plugin

*Identity:* ranged fire. Builds Frenzy from a distance, marks targets, burns an area. *Dialog †:* “Fiend: a fire caster. Mark, burn and detonate from range. You are fireproof but frail.”

**Soul Siphon (passive).** Kills of hostile mobs heal you (2 HP at base). Immune to fire. *Price:* max health reduced by 40% (25% at T3). *Tiers:* T1 more healing, sturdier body, Orb burns longer. T2 more healing, Orb +2 damage. T3 peak healing (5 HP) and health, Orb burns longest.

**Infernal Orb (slot 4, Fire Charge texture).** Right click, 1.7 s cooldown: a bolt of fire (range 24), 3 damage, ignites for 3 s (4 s at T1, 5 s at T3). No mark. Each bolt that lands builds 1 Frenzy.

**1 Hexfire** *(formerly Hexbolt; the internal id and config keys are still `hexbolt`).* A charged volley. Casting slows you (Slowness III) while three Fire Charges form around you over 2.5 s, then they fire 2 ticks apart in a tight 3° fan, each along your aim at its own release. Fire Charges are ItemDisplays, so they never break or ignite blocks. Each bolt deals 3.5 damage and **marks** its target for 8 s (marked enemies take +25% damage). The cooldown (8 s) starts when the volley is released. Taking more than 6 damage while charging fizzles it and refunds half the cooldown. The volley is one cast: Frenzy is spent on the first bolt that lands, and a volley that hits nothing keeps it. Frenzy adds 0.3 damage per stack to each bolt, and 3 stacks make marks last 2 s longer. Killing a marked enemy gives the skill back at once. *T1:* bolts ignite (3 s) and slow (2 s); faster bolts, 2.3 s charge, 7 s cooldown. *2A:* each bolt pierces up to 2 enemies. *2B:* the volley chains to 2 nearby enemies (3 damage), once per volley from the first bolt that lands. *T3:* the mark spreads when its target dies; marks give +30%; 2.0 s charge, 6 s cooldown.

**2 Hellcircle.** A ground circle (radius 3.5, 6 s) that pulses 2 damage and slows enemies inside (Slowness II). Frenzy adds 0.5 damage per pulse per stack. Cooldown 16 s, cast range 18. *T1:* erupts on cast (6 damage), throwing enemies into the air; larger circle (4.5), cooldown 14 s. *2A:* lingers 4 s longer. *2B:* summons an imp for 12 s (imps are tagged: never valid targets, drop nothing, no Essence). *T3:* pulls enemies to the center. **Ember Step:** recast within 4 s to teleport into the circle, healing 2 HP, with a Speed II burst and a fire burst that knocks adjacent enemies back.

**3 Cataclysm (ultimate).** Needs full Frenzy. Rooted channel (1.5 s) with a shrinking telegraph, then a blast (damage 20, radius 8, cast range 24). Marked enemies take x1.5 and detonate for 6 on their neighbours (radius 3, at most 3 times per enemy). Leaves burning ground for 5 s. More than 6 damage taken while channeling fizzles it (50% cooldown refund). Cooldown 100 s. *T1:* 1.2 s channel, cooldown 90 s. *2A:* radius 10. *2B:* damage x1.4 and burning ground lasts 10 s. *T3:* each kill refunds 25% of the cooldown, survivors are marked for 8 s (+25% damage), cooldown 80 s.

**Frenzy.** Orb hits (+1), a Hexfire volley on a burning target (+1) and on an already marked target (+1), each paid once per volley, a Hellcircle pulse that touches a marked enemy (+1, at most once per pulse), kills, normal full-charge hits.

**Weak to:** being caught, low health, enemies that close the distance.

---

[← Lycan](Lycan) · [All forms](Home) · [Frostling →](Frostling)

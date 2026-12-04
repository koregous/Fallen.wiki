# Ghoul

> **Form id:** `ghoul` · **Status:** In the plugin

*Identity:* no burst, all patience. Weak at first, then the poison snowballs. *Dialog †:* “Ghoul: a poisoner. Stack venom, spread it, and wait. You can only eat rotten food.”

**Venom (core mechanic).** A custom damage-over-time (vanilla Poison cannot kill): one record per target, damage skips armor, hurt flash and poise, and a lethal pulse credits the kill and Essence to you. Each stack adds 0.2 per pulse (cap 10). Pulse interval is `max(0.4, 1.0 - 0.06 x stacks)` s. Lasts 6 s, refreshed by new stacks. **Virulence:** every 1.5 s of continuous poison it deals +10% more, up to +100%. Every target also takes 0.2% of its max health per stack per pulse (capped at 1.5 per pulse), so the poison still works on very large health pools. Venom never builds Frenzy or poise.

**Contagion (passive).** Immune to Poison, Wither and Hunger. *Price (Tainted Blood):* only rotten flesh, spider eye, poisonous potato and pufferfish can be consumed. *Feast (the only healing):* a pulse on a target with 5+ stacks heals 0.15 HP (max 1 HP/s); a poisoned enemy dying heals 1 HP. *Rot:* an enemy that dies with 3+ stacks leaves a Rot Field (radius 2.5, 6 s) that adds 1 stack per second to enemies only. Max 4 per Ghoul. *Tiers:* T1 Venom lasts 8 s. T2 Fang +2 damage. T3 stack cap 12, Rot Fields 9 s, Fang adds 2 stacks.

**Venom Fang (slot 4, Golden Sword texture).** 4 damage, 1.4 attack speed. Only a full-charge hit adds a stack.

**1 Toxic Vial.** An arcing vial (range 14, never breaks blocks). A direct hit adds 3 stacks, and it bursts into a poison field (radius 3, 5 s, 1 stack per second). Frenzy is spent only on a direct hit, for extra stacks. Cooldown 10 s. *T1:* larger field, shorter cooldown. *2A Lingering:* 8 s field. *2B Weeping:* Weakness I inside. *T3:* second charge.

**2 Pestilence.** Aim at an enemy with 2+ stacks (or it takes the nearest poisoned one): half its stacks (rounded up) are copied to every enemy within 6 blocks, sharing its Venom clock. Refused for free if nothing is poisoned or nobody is near. *T1:* radius 8, shorter cooldown. *2A Epidemic:* copies all stacks. *2B Carrier:* infected enemies leave a Rot Field on death whatever their stacks. *T3:* infected enemies keep passing 1 stack per second to neighbors for 6 s.

**3 Blight (ultimate).** A radius 8 zone follows you for 8 s: enemies inside gain 1 stack per 0.5 s, their Venom pulses at **twice the speed** and Virulence builds twice as fast. It adds no burst. Cooldown 90 s. *T1:* 10 s zone, 80 s cooldown. *2A Plague:* stack cap 20 inside. *2B Miasma:* Slowness I inside. *T3:* kills inside heal 2 HP and leave a Rot Field; cooldown 70 s.

**Frenzy.** Full-charge Fang hits, kills, +1 for a kill on a target with 5+ stacks, +1 for a Pestilence that reaches 3+ enemies. Hit-chain: Vial 0.5 s, Pestilence 0.3 s, Blight 0.5 s. Kill-chain: Vial and Pestilence 2 s.

**Weak to:** the first ten seconds of any fight, burst damage, being starved of rotten food.

---

[← Hollow](Hollow) · [All forms](Home) · [Harpy →](Harpy)

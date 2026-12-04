# Raiju

> **Form id:** not in the plugin yet · **Status:** Planned (design only) · the Stormcaller kit under its new name (no `stormcaller` id exists in this build)

*Identity:* charge them, then let the chain run. Weak against one target, brutal against a packed group. *Dialog:* “Raiju: charge enemies, then discharge them in a chain. Strong against groups, weak alone. Rain and water slow you.”

**Static (passive).** **Charge:** full-charge Rod hits and skill hits put Charge on an enemy (1 per hit, cap 5, 6 s, refreshed by new Charge), shown as sparks. **Discharge:** right click with the Rod (2 s cooldown) strikes the enemy you aim at (range 20, line of sight) for `3 + 1.5 per Charge`, then **chains** to up to 3 enemies within 5 blocks of the last link at 70% of the previous link’s base damage, **charged enemies first**. Every enemy hit loses its Charge. Uncharged chained enemies gain 1 Charge. A cast with no target costs nothing. Lightning is visual only (`strikeLightningEffect` plus particles), so no fires or mob conversions. *Price (Conductive):* Slowness I in rain (open sky) or water. Harsh option: halves your Charge cap in iron, chainmail or gold armor. *Tiers:* T1 Charge lasts 8 s, chain length 4. T2 Rod +2 damage. T3 Charge cap 7, chain jumps 6 blocks.

**Lightning Rod (slot 4).** 4 damage, 1.4 attack speed. A full-charge hit adds 1 Charge and builds Frenzy. Right click is Discharge. No block interaction.

**1 Static Field.** A zone (radius 4, 6 s) at your aim (range 12): enemies inside gain 1 Charge per second, up to 3 from the field alone. Spends Frenzy for radius. Cooldown 10 s. *T1:* larger radius, shorter cooldown. *2A Storm Cell:* every 2 s the field fires a free 50% Discharge at the most charged enemy. *2B Magnetic:* enemies are slowly drawn to the center. *T3:* second charge, field Charge cap 5.

**2 Thunderstep.** Dash 8 blocks along your aim, leaving a lightning strike where you started (radius 3, damage, 1 Charge to all). Short Speed burst on arrival. Cooldown 12 s. *T1:* longer dash, shorter cooldown. *2A Afterimage:* a second strike where you arrive. *2B Arc Flash:* the strike stuns 0.5 s. *T3:* second charge; dashing through a charged enemy discharges it for free.

**3 Tempest (ultimate).** A storm (radius 12, 8 s): every 0.5 s a bolt hits the most charged enemy and chains, and everyone inside gains 1 Charge per second. Your Conductive Slowness is off while it lasts. Cooldown 90 s. *2A Supercell:* radius +3, bolts every 0.35 s. *2B Conductive Storm:* chains reach 2 more enemies. *T3:* kills extend the storm 1 s and refund 3 s of cooldown.

**Frenzy.** Normal hits and kills, +1 for a Discharge that hits 3+, +1 for a Thunderstep strike that hits 2+. Hit-chain: Field 0.5 s, Thunderstep 0.3 s, Tempest 0.5 s. Kill-chain: Field and Thunderstep 2 s.

**Weak to:** single targets, rain and water, being caught away from a pack.

---

[← Harpy](Harpy) · [All forms](Home) · [Siren →](Siren)

# Siren

> **Form id:** `siren` · **Status:** Planned (design only, not in the plugin yet) · new form, your own design

Passive id `UNDERTOW`, skill ids `SIREN_CALL`, `ENTHRALL`, `MAELSTROM`. Color `0x1F6FE5`.

*Identity:* lure them in, then turn them on each other. Weak alone and in dry places, strongest in a crowd near water. It is the natural opposite of Raiju (Conductive makes Raiju slow in water, Undertow makes the Siren better in it). *Dialog:* “Siren: a lure. Pull enemies together and turn them on each other. Weak alone, and slow when dry.”

**Undertow (passive).** Water Breathing (no drowning) and a swim speed bonus, always on. You are **Wet** while in water, in rain with open sky, or inside your own Maelstrom, and for 8 s after. While Wet, your skills have +25% range. *Price (Parched):* while you are **not** Wet, your skill cooldowns recover 30% slower. This is a cooldown tax, not a damage tax, so a dry Siren is slower but never helpless. A kill makes you Wet for 3 s, so a fight in a dry desert is rough at the start and eases once you are winning. *Tiers:* T1 Wet lingers 12 s after leaving water. T2 Conch +2 damage. T3 Parched penalty drops to 15%, a kill makes you Wet for 6 s.

**Song Conch (slot 4, Nautilus Shell texture).** 3 damage, 1.6 attack speed. A full-charge hit builds Frenzy. **Right click, Tug** (cooldown 3 s, range 14, line of sight): yanks the enemy you aim at up to 4 blocks toward you and deals 2 damage. It drags a ranged mob into melee or pulls a threat off an ally. Bosses (100+ max health) and flying mobs are not moved. A Tug with no target costs nothing.

**1 Siren Call.** A cone (range 12, 8 wide at the end) pulls every enemy in it up to 5 blocks toward you and leaves them clumped and slowed (Slowness II) for 1 s. 3 damage. Spends Frenzy for range. Cooldown 9 s. *T1:* wider cone, cooldown 7 s. *2A Chorus:* after the pull, a 2 s hum keeps drawing them gently in. *2B Riptide:* pulled enemies that collide with another enemy or a wall take 3 bump damage. *T3:* second charge, +1 Frenzy when it pulls 3+ enemies.

**2 Enthrall.** Aim at a hostile (range 14, line of sight): for 4 s it stops targeting you and attacks the nearest **other** hostile within 8 blocks, dealing x1.5 damage. Its damage and kills are credited to you. Your own hits do not break it. Refused for free if no other hostile is within 8 blocks. Bosses are immune. Cooldown 12 s. *T1:* lasts 6 s, cooldown 10 s. *2A Duet:* enthralls the 2 enemies nearest your aim. *2B Lament:* when it ends, the target takes 50% of the damage it dealt while enthralled, ignoring armor. *T3:* second charge; each kill by an enthralled mob gives you +1 Frenzy.

**3 Maelstrom (ultimate).** Needs full Frenzy, spends all (each stack adds 0.5 s). A whirlpool at your aim (range 16, radius 8, 6 s): enemies inside are dragged toward the center and slowed (Slowness II). Every 0.5 s each takes `1.0 + 0.4 per other enemy inside` (cap +4), ignoring armor, so the tighter the pack, the harder it hits. When it ends, a surge throws survivors outward for burst damage. Visual only, no real water blocks. Allies are never hit. Bosses are slowed but not dragged. Cooldown 90 s. *2A Abyss:* radius +2, duration +2 s. *2B Backwash:* the surge enthralls up to 3 survivors for 3 s. *T3:* kills inside extend it 1 s, cooldown 80 s.

**Frenzy.** Full-charge Conch hits, kills, +1 for a Call that pulls 3+, +1 for a kill made by an enthralled mob. Hit-chain: Call 0.5 s, Enthrall 0.3 s, Maelstrom 0.5 s. Kill-chain: Call and Enthrall 2 s.

**Weak to:** a lone enemy (nothing to turn it on), bosses (immune to control), dry biomes early in a fight, flyers.

<details>
<summary>Design notes (developer)</summary>

**Why this design.** The sprite is a hooded abyssal figure with a glowing blue core and a body that dissolves into water at the bottom. Water, song and control fit that. It also fills the one gap in the roster: nobody **moves enemies around** or **makes them fight each other**. Lycan, Wraith and Harpy are melee or positional, Fiend and Raiju are damage, Frostling slows, Draugr and Hollow tank and summon, Ghoul poisons. The Siren is the control and combo form: low damage on its own, but it sets up every other form’s best moment.

**Config sketch.**

```yaml
skills:
  undertow:
    wet-linger-seconds: [8, 12, 12, 12]
    wet-range-bonus: 0.25
    parched-cooldown-slow: [0.30, 0.30, 0.30, 0.15]
    kill-wet-seconds: [3, 3, 3, 6]
    weapon-damage: [3, 3, 5, 5]
    weapon-attack-speed: 1.6
    tug-range: 14
    tug-pull-blocks: 4
    tug-cooldown: 3.0
  siren_call:
    range: 12
    pull-blocks: 5
    hold-slow-seconds: 1.0
    cooldown: [9, 7, 7, 7]
  enthrall:
    range: 14
    seconds: [4, 6, 6, 6]
    damage-multiplier: 1.5
    partner-radius: 8
    immune-max-health: 100
    cooldown: [12, 10, 10, 10]
  maelstrom:
    ultimate: true
    radius: [8, 8, 10, 8]
    duration-seconds: [6, 6, 8, 6]
    base-damage: 1.0
    per-neighbor-damage: 0.4
    neighbor-cap: 10
    cooldown: [90, 90, 90, 80]
```

**Implementation notes.**

- New `EnthrallManager`: one record per mob (end time, source Player). Set the mob’s target to the nearest other valid hostile every few ticks, and cancel `EntityTargetEvent` when the new target is the Siren. Credit damage and kills to the Siren via the existing `dealQuiet` path. Clear on death, form change, relog and dawn.
- Pulls and Tug are velocity impulses toward the caster, clamped so enemies stop 1.5 blocks short and never end up inside blocks. Skip bosses and flyers.
- Wet state: a timestamp on `Session`, refreshed in `PassiveEffects.tick` when in water or rain (reuse the open-sky check from the Frostborn snow code; there is no Skyborne code in this build yet). Parched scales cooldown tick rate rather than cooldown length, so branches and kill-chains still stack normally.
- Maelstrom is particles only (`BUBBLE_POP`, `NAUTILUS`, `SPLASH`; check constant names on your Paper build). Count neighbours once per pulse.
- Players are never charmed, pulled by Enthrall or hit by Maelstrom drag. Enthrall is mobs only, so there is no PvP mind control. Tug and Call can move hostile **monster-form** players only if you want that. Default is off.
- Stagger: only the Conch hit and the Maelstrom surge count toward poise.

**Open questions.**

- Should Enthralled kills give full Essence? A mob farm becomes easy. I would credit it at 50% † if it feels too good.
- Is a 30% cooldown tax enough of a price? If servers are mostly dry, raise it. If the Siren feels dead in deserts, let skills (not just kills) grant 2 s of Wet.
- Riptide bump damage depends on mobs actually colliding. If it rarely triggers, add a flat 1 damage on pull with the bump as a bonus.

</details>

---

[← Raiju](Raiju) · [All forms](Home) · [Lycan →](Lycan)

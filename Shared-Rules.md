# Shared rules

These rules apply to every form that is in the plugin today (Lycan to Ghoul). The planned forms are designed to follow them.

- **Hotbar.** Shift + Space toggles skill mode. In skill mode, hotbar 1–3 are skills, 4 is the signature weapon and 5 is the Frenzy pane. Skill 3 is the ultimate: it needs full Frenzy, spends all of it, and a refused cast costs nothing. There is a short global cooldown between casts, and scroll bursts are ignored in skill mode.
- **Tiers.** Passive and each skill have Tier 1, Tier 2 (branch A or B) and Tier 3. Tier 2 of the passive is usually the weapon getting +2 damage (the Wraith’s Shadow Dagger gets +1).
- **Frenzy.** Maximum 6. Built by full-charge hits (attack charge 0.9 or more) and kills on valid targets, plus the form-specific sources listed in each kit. Spam-clicks build nothing. All stacks drop after 6 s without a gain. Skills spend Frenzy when they land (a missed Pounce or a Hexfire volley that hits a wall keeps your stacks); Howl, Hellcircle and the ultimates spend it on cast.
- **Cooldown chains.** Full-charge melee hits shorten cooldowns a little (`hit-chain`), and kills shorten them more (`kill-chain`, plus 1 Frenzy per kill). The numbers differ per form; the common pattern is 0.3–0.5 s per hit and 1.5–3 s per kill, and every ultimate has a hit-chain. Frostling, Wraith, Draugr and Hollow ultimates also get a 1.5 s kill-chain; Lycan’s Blood Moon, Fiend’s Cataclysm and Ghoul’s Blight do not. Read the real values in `config.yml` under `hit-chain` and `kill-chain`.
- **Stagger.** Hit-built poise: enough poise staggers a target. Skill hits below 3 damage (bleeds, pulses) do not count.
- **Safety.** Skill damage goes through `deal()`, so kills and Essence are credited to the caster. Nothing breaks, ignites or converts real blocks or mobs. Allies, Thralls and imps are never valid targets.
- **Naming note.** Wraith’s skill *Hollow Cloak* shares a word with the Hollow form. If it bothers you, rename the skill to *Umbral Cloak* †. The skill id would not need to change.
- **Renamed skill.** Fiend’s skill 1 is now *Hexfire* (it was *Hexbolt*). Only the display name changed; ids and config keys stay `hexbolt`.

---

[All forms](Home)

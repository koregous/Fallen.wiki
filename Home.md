# Fallen wiki

Welcome to the Fallen wiki. Fallen is a Paper plugin where you play as a monster form. Each form has its own identity, passive, signature weapon and three skills with upgrade branches.

This wiki collects the form kits: what each form does, what it costs you, and what it is weak to.

## Reading the pages

- **Status.** *In the plugin* means the form exists in the code today (Lycan to Ghoul). *Planned* means a design that is not built yet (Harpy, Raiju, Siren).
- **†** marks anything that is a proposal or a filled-in guess, not taken from the README or config. Every number is a first suggestion for `config.yml`.
- The seven forms in the plugin were checked against the source and `config.yml`. Planned forms (Harpy, Raiju, Siren) are designs only and have not been checked against any code. Nothing has been verified against a compiled build.

## The eleven forms

| # | Form | Identity | Passive | Price | Weapon (slot 4) | Skills 1 / 2 / 3 | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [Lycan](Lycan) | Melee bleed brawler | Pack Instinct | Slowed while burning | Claws | Pounce / Howl / Blood Moon | In the plugin |
| 2 | [Fiend](Fiend) | Ranged fire and marks | Soul Siphon | Low max health | Infernal Orb | Hexfire / Hellcircle / Cataclysm | In the plugin |
| 3 | [Frostling](Frostling) | Slow, then burst | Frostborn | Fire deals 1.5x | Frostblade | Icedust / Glacial Pulse / Winter Storm | In the plugin |
| 4 | [Wraith](Wraith) | Backstab assassin | Veilwalk | Slowed in bright light | Shadow Dagger | Shadowstep / Hollow Cloak / Eclipse | In the plugin |
| 5 | [Draugr](Draugr) | Bank hits, return them | Grudge | Halved regeneration | Bone Maul | Bonewall / Grave Slam / Reckoning | In the plugin |
| 6 | [Hollow](Hollow) | Fragile summoner | Soulbound | -6 max health | Soul Scythe | Bone Spear / Soul Harvest / Legion | In the plugin |
| 7 | [Ghoul](Ghoul) | Patient stacking poison | Contagion | Only rotten food | Venom Fang | Toxic Vial / Pestilence / Blight | In the plugin |
| 8 | [Harpy](Harpy) | Aerial diver | Windborn | Bad indoors | Skyspear | Updraft / Gale / Skyfall | Planned |
| 9 | [Raiju](Raiju) | Chain lightning vs groups | Static | Conductive (rain, water) | Lightning Rod | Static Field / Thunderstep / Tempest | Planned |
| 10 | [Siren](Siren) | Lure, pull, turn enemies on each other | Undertow | Parched (slow cooldowns when dry) | Song Conch | Siren Call / Enthrall / Maelstrom | Planned |
| 11 | [Seraph](Seraph) † | Judge and healer, team support | Grace | Luminous (seen from afar, -4 max health) | Halo Staff | Smite / Mercy / Heaven's Gate | Planned (needs all ten forms) |

**Colors (chat and boss bar).** Colors in the plugin today (`Form.java`): Lycan red, Fiend dark purple, Frostling aqua, Wraith `0x7F8FA6`, Draugr `0x4F8A8B`, Hollow `0xC9B37E`, Ghoul `0x7FA02A`. Proposals †: Harpy `0xF2EBB8`, Raiju `0x1EA0FF`, Siren `0x1F6FE5`, Seraph `0xFFC83D` (no color exists for them yet). You could also recolor the existing forms to match the sprites †: Lycan `0xB31B1B`, Fiend `0xE5391E`, Frostling `0xC8F6FF`, Wraith `0x8A1C2B`, Draugr `0xD1D1B8`, Hollow `0x8A8E96`. That is optional and is not what the plugin uses today.

## More

- [Shared rules](Shared-Rules): hotbar, tiers, Frenzy, chains and safety rules that apply to every form.
- [Combos](Combos): form combinations worth testing.
- [Design notes](Design-Notes): balance flags and the checklist for adding the planned forms.

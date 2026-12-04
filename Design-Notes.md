# Design notes

Notes for whoever maintains the kits. Player-facing pages are the [form pages](Home).

## About the source document

- This pulls the README, the Skyborne design and the Stormcaller design into one template, and includes the **Siren** kit, which is your own design.
- **Harpy** is the Skyborne kit and **Raiju** is the Stormcaller kit. The plugin has no `skyborne` or `stormcaller` form yet, so there is nothing to rename in code. When you add them, pick the ids now: keep `skyborne` and `stormcaller` as ids and change only the display names, so config keys and saves stay stable later.
- **†** marks anything that is not in the docs and that I filled in or proposed. Everything else is taken from the design files. Every number is a first suggestion for `config.yml`.
- Every kit has the same shape: identity, dialog line, passive with price and tiers, signature weapon, skills 1–3 with upgrade branches, Frenzy sources, and a note on weaknesses.

## Roster balance flags

- **Environment prices are crowded:** Frostling (snow), Wraith (light), Harpy (roof), Raiju (wet) and Siren (dry) each depend on where you stand. That is a strong identity, but check that every form has a place on your server where it is at least playable.
- **Raiju vs Fiend:** keep Raiju damage dependent on the chain and its 70% falloff, not on big area bursts.
- **Hollow vs Siren:** both take control of mobs. Make sure Enthralled mobs never count as Thralls, never get replaced by Soulbound, and never block the Thrall cap.
- **Ultimates:** all ten need full Frenzy and have cooldowns around 70–90 s. If one form reaches its ultimate much faster than the others, adjust Frenzy sources, not the cooldown.
- **Everything marked † is untested.** The README’s “not compiled” warning applies to all of it.

## Adding Siren, Harpy and Raiju to the plugin

- Add `SIREN` to `Form` and `Form.monsters()`, new `Skill` entries, dialog and tutorial strings, and a README section.
- Decide the ids for Harpy and Raiju (see the note above), then add display names, dialogs, tutorials, boss bars and README sections for them.
- Colors live in `Form.java`. Add colors for the new forms there, and update any boss bar color config.
- `Form.monsters()` is the menu order (currently Lycan to Ghoul).

---

[All forms](Home)

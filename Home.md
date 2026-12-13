# RelicsJS Wiki

> **Language**: **English (Default)** | [简体中文](Home-zh)

**RelicsJS** is a full-featured **KubeJS 7** addon for **Relics (`0.12.x`, Minecraft `1.21.1` NeoForge)** — allowing modpack authors to create complete custom relics in pure JavaScript and dynamically customize every existing relic without writing Java.

## Supported Versions

| Minecraft | Loader | Target Relics Version | KubeJS |
|---|---|---|---|
| `1.21.1` | NeoForge | `0.12.13+` (`OctoLib` + `Curios`) | KubeJS 7 |
| `1.20.1` | Forge | `0.8.0.13+` (`OctoLib` + `Curios`) | KubeJS 6 |

## Documentation Pages

- [**Custom Relics Builder (`relics:relic` / `relics:item`)**](Custom-Relics) — Zero-Java wearable Curios & inventory/hand relics, abilities, scaling curves, active/toggle/charge casts, research constellations, multi-relic synergies, loot pools, dynamic attributes & extra Curios slots.
- [**Template & Loot Modification**](Template-and-Loot-Modification) — Modify any vanilla Relics or addon relic via `RelicEvents.modifyTemplate`, `RelicEvents.cacheKey`, and `RelicEvents.modifyLoot`.
- [**12 Lifecycle Events (`RelicEvents`)**](Events) — Full event reference (`experienceChange`, `levelChange`, `abilityModeSwitch`, `synergyModeSwitch`, `researchChange`, `abilityActivate`, `reroll`, `rankup`, `dismantle`, etc.).
- [**Runtime API Bindings**](Runtime-API) — `RelicAPI`, `RelicRank`, `RelicLoot`, and `RelicRegistry` global helpers.

## Links

- **GitHub Repository**: https://github.com/hp3081925122/RelicsJS
- **CurseForge**: https://www.curseforge.com/minecraft/mc-mods/relicsjs
- **License**: MIT License

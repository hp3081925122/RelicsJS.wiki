# Runtime API Bindings

> **Language**: **English** | [简体中文](Runtime-API-zh)

RelicsJS exposes 4 global runtime bindings usable across scripts: `RelicAPI`, `RelicRank`, `RelicLoot`, and `RelicRegistry`.

## 1. `RelicAPI`

- **Detection & Data**: `RelicAPI.isRelic(stack)`, `RelicAPI.getData(entity, stack)`, `RelicAPI.getAbilityData(entity, stack, abilityId)`
- **Level, XP & Rank**: `getLevel`, `getMaxLevel`, `setLevel`, `addLevel`, `getExperience`, `setExperience`, `addExperience(entity, stack, amount)`, `addExperience(entity, stack, abilityId, sourceId, amount)`, `getRank`, `setRank`, `addRank`, `rankup`
- **Quality & Progress**: `getQuality`, `getProgress`, `isFlawless`
- **Ability Stats**: `getStatValue`, `getStackedStatValue`, `getStatQuality`, `setStatQuality`, `setStatOverride`, `randomizeStats`
- **Cooldown & Modes**: `getCooldown`, `setCooldown`, `addCooldown`, `getMode`, `setMode`, `cycleMode`
- **Unlock, Research & Activation**: `isAbilityUnlocked`, `isAbilityAvailable`, `setAbilityEnabled`, `isResearched`, `completeResearch`, `resetResearch`, `activateAbility(player, stack, abilityId[, stage])`
- **Metrics & Synergies**: `addMetric`, `getMetric`, `isSynergyUnlocked`, `getSynergyStatValue`
- **Entity Lookup & Cache**: `findRelics(entity, itemId)`, `hasRelic(entity, itemId)`, `clearTemplateCache()`

## 2. `RelicRank`

Manage per-player Relic Rank Points (automatically synced to clients):

- `RelicRank.getPoints(player, itemId)`
- `RelicRank.setPoints(player, itemId, amount)`
- `RelicRank.addPoints(player, itemId, delta)`

## 3. `RelicLoot`

- `RelicLoot.preset(name)` — Returns a copy of a built-in `LootEntry` preset
- `RelicLoot.getPresetNames()` — Lists all built-in preset names
- `RelicLoot.getCachedEntryCount()` — Number of active chest loot entries
- `RelicLoot.refreshCache(itemId)` / `RelicLoot.refreshAll()` — Rebuild runtime chest loot cache

## 4. `RelicRegistry`

- `RelicRegistry.getAllRelics()` — All registered relic item IDs
- `RelicRegistry.getScalingModels()` — All registered scaling model IDs
- `RelicRegistry.getContainers()` — All registered relic container IDs (`relics:curios`, `relics:inventory`, `relics:hands`, ...)
- `RelicRegistry.getAbilities(itemId)` — Ability IDs of a relic
- `RelicRegistry.getSynergies(itemId)` — Synergy IDs of a relic

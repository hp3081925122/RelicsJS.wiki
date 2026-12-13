# Template & Loot Modification

> **Language**: **English** | [简体中文](Template-and-Loot-Modification-zh)

RelicsJS hooks directly into Relics `0.12.x`'s `ModifyRelicTemplateEvent`, `GatherRelicTemplateCacheKeyEvent`, and `RelicLootModifier` so you can rebalance **any** vanilla Relics or third-party relic without mixins or fragile JSON overrides.

## Modifying Any Existing Relic Template (`server_scripts`)

```javascript
RelicEvents.modifyTemplate(event => {
  if (event.itemId === 'relics:ghostly_mantle') {
    event.modifyAbility('fog', ab => {
      ab.requiredLevel(0)
        .modifyStat('duration', st => {
          st.initialValue(12.0, 15.0)
            .targetValue('multiplicative_base', 30.0)
        })
        .clearResearch() // removes the constellation unlock gate
    })

    event.modifyLeveling(lvl => {
      lvl.initialCost(50)
         .step(50)
         .maxRank(7)
    })
  }
})
```

Available template mutators on `event`:
- `event.activeContainers(['curios', 'inventory'])`
- `event.modifyLeveling(lvl => ...)`
- `event.modifyLoot(loot => ...)`
- `event.ability(id, ab => ...)` / `event.modifyAbility(id, ab => ...)` / `event.removeAbility(id)`
- `event.synergy(id, syn => ...)` / `event.modifySynergy(id, syn => ...)` / `event.removeSynergy(id)`

## Dynamic Per-Player Cache Keys (`RelicEvents.cacheKey`)

Relics caches computed `RelicTemplate` instances by `(item, rank)` for performance. If your `modifyTemplate` script depends on player dimension, tags, or stages, register a cache key (or disable caching for that relic):

```javascript
RelicEvents.cacheKey(event => {
  if (event.itemId === 'relics:ghostly_mantle' && event.player != null) {
    event.addKey('dimension', event.player.level.dimension.toString())
    // Or event.disableCache() for always-fresh templates
  }
})
```

## Modifying Chest Loot Pools (`RelicEvents.modifyLoot`)

Runs automatically on server start and `/reload`, updating default loot templates and hot-refreshing `RelicLootModifier.LOOT_ENTRIES`:

```javascript
RelicEvents.modifyLoot(event => {
  event.clear('relics:clot_of_time')
  event.addPreset('relics:clot_of_time', 'the_end', 150)
  event.addEntry('relics:clot_of_time', e => {
    e.dimension('minecraft:the_end')
     .biome('.*')
     .table('minecraft:chests/end_city_treasure')
     .weight(300)
  })
})
```

Built-in loot presets: `wildcard`, `overworld`, `nether_like`, `the_nether`, `end_like`, `the_end`, `desert`, `savanna`, `forest`, `mountain`, `aquatic`, `tropic`, `taiga`, `plains`, `swamp`, `frost`, `cave`, `sculk`, `village`, `bastion`, `mineshaft`.

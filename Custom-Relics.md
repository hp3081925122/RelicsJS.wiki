# Custom Relics Builder

> **Language**: **English** | [简体中文](Custom-Relics-zh)

Register custom relics inside `StartupEvents.registry('item', event => ...)` using two built-in item builder types:

- **`'relics:relic'`**: Wearable Curios relic (`WearableRelicItem implements IRelicItem, ICurioItem`), active in `curios` by default.
- **`'relics:item'`**: Inventory / hand-held relic (`RelicItem implements IRelicItem`), active in `inventory` by default.

## Built-in Quality-of-Life Automations

1. **Auto Curios Slot Tagging**: `.curioSlot('ring', 'charm')` automatically injects `curios:<slot>` item tags.
2. **Auto Fallback Localization**: `.description(...)`, `.displayName(...)`, `.rankModifier(...)`, `.experienceSource(...)`, `.metric(...)`, and `.modeText(...)` automatically generate `relics.description.<itemPath>.*` entries (still overridable by resource packs).
3. **Auto Fallback Item Textures**: If you omit `.texture(...)` and no custom asset exists, RelicsJS automatically falls back to a safe Relics texture so custom relics never render as purple-black missing textures.
4. **Cross-Namespace Ability & Synergy Icons**: `.icon('relics:textures/abilities/midnight_mantle/starfall.png')` lets you reuse any built-in Relics icon or load textures from your own namespace (`kubejs:textures/abilities/<itemPath>/<icon>.png`).

## Complete Example (`startup_scripts`)

```javascript
StartupEvents.registry('item', event => {
  event.create('kubejs:astral_ring', 'relics:relic')
    .displayName('Astral Ring')
    .description('A celestial ring channeling starlight for dashes and haste.')
    .curioSlot('ring')
    .activeContainers(['curios'])
    .leveling(lvl => {
      lvl.scalingModel('additive') // additive, multiplicative_base, exponential, exponential_decay, exponential_saturation, logarithmic, radical
         .initialCost(100)
         .step(100)
         .maxRank(5)
         .rankupCost(2000)
    })
    .loot(loot => {
      loot.preset('overworld')
          .preset('end_like', 400)
          .entry(e => e.dimension('minecraft:the_end').biome('.*').table('.*:chests/.*').weight(350))
    })
    .ability('star_dash', ab => {
      ab.displayName('Star Dash')
        .description('Dash forward %1$s blocks. Cooldown: %2$s seconds.')
        .icon('relics:textures/abilities/midnight_mantle/starfall.png')
        .requiredLevel(0)
        .requiredRank(0)
        .levelContribution(10)
        .levelWeight(1)
        .rankModifier(2, 'star_shield', 'Grants temporary Star Shield absorption upon dashing.')
        .activation('instantaneous', act => {
          act.predicate('not_in_water', 'cast', ctx => !ctx.player.isInWater())
        })
        .stat('distance', st => {
          st.initialValue(3.0, 5.0)
            .targetValue('multiplicative_base', 14.0)
            .thresholdValue(1.0, 20.0)
            .stacking('parallel')
            .round(1)
        })
        .stat('cooldown', st => {
          st.initialValue(12.0, 8.0)
            .targetValue('multiplicative_base', 2.5)
            .round(1)
        })
        .experienceSource('dash_cast', '+10 experience per dash')
        .metric('dashes', 'Total Dashes', 'int')
        .research(r => {
          r.star(0, 8, 8).star(1, 20, 8).star(2, 20, 20).star(3, 8, 20)
           .link(0, 1).link(1, 2).link(2, 3).link(3, 0)
        })
        .onActivate(ctx => {
          if (ctx.stage !== 'start') return
          const dist = ctx.stat('distance')
          const cdTicks = Math.round(ctx.stat('cooldown') * 20)
          const look = ctx.player.lookAngle
          ctx.player.addDeltaMovement(look.x() * dist * 0.35, 0.25, look.z() * dist * 0.35)
          ctx.player.hurtMarked = true
          ctx.setCooldown(cdTicks)
          ctx.addExperience('dash_cast', 10)
          ctx.addMetric('dashes', 1)
          if (ctx.hasRankModifier('star_shield')) {
            ctx.player.potionEffects.add('minecraft:absorption', 100, 1)
          }
        })
    })
    .ability('starlight_aura', ab => {
      ab.displayName('Starlight Aura')
        .description('Increases movement speed by %1$s%%.')
        .icon('relics:textures/abilities/midnight_mantle/constellation.png')
        .requiredLevel(5)
        .modes(['enabled', 'disabled'])
        .modeText('enabled', 'Enabled', 'Increases movement speed by %1$s%%.')
        .modeText('disabled', 'Disabled', 'Aura is disabled.')
        .stat('speed', st => {
          st.initialValue(0.08, 0.12)
            .targetValue('additive', 0.35)
            .formatPercent(1)
        })
    })
    .synergy('astral_echo', syn => {
      syn.displayName('Astral Echo')
         .description('Resonates with Clot of Time to boost effects by %1$s%%.')
         .icon('relics:textures/abilities/clot_of_time/rewind.png')
         .requireRelic('relics:clot_of_time', 'rewind')
         .stat('bonus', st => st.value(0.15, 0.30).formatPercent(0))
    })
    .attributeModifiers((entity, stack, ctx) => {
      if (ctx.isAbilityAvailable('starlight_aura') && ctx.mode('starlight_aura') !== 'disabled') {
        ctx.addAttribute('minecraft:generic.movement_speed', ctx.stat('starlight_aura', 'speed'), 'multiply_base')
      }
    })
    .slotModifiers((entity, stack, ctx) => {
      if (ctx.rank >= 3) ctx.addSlot('charm', 1)
    })
    .onCurioTick((slotCtx, stack, ctx) => {})
    .onEquip((slotCtx, prevStack, stack, ctx) => {})
    .onUnequip((slotCtx, newStack, stack, ctx) => {})
    .onInventoryTick((level, entity, stack, slot, selected, ctx) => {})
})
```

## Portable Relic Example (`'relics:item'`)

```javascript
StartupEvents.registry('item', event => {
  event.create('kubejs:chrono_charm', 'relics:item')
    .displayName('Chrono Charm')
    .description('A pocket relic activated from the hand.')
    .ability('pulse', ab => {
      ab.displayName('Time Pulse')
        .description('Triggers a temporal pulse.')
        .stat('power', st => st.initialValue(1, 2).targetValue('additive', 5).round(1))
    })
    .onUse((level, player, hand, stack, ctx) => {
      if (!level.isClientSide()) {
        ctx.addExperience('pulse', 'use', 5)
      }
      return true
    })
})
```

## `RelicRuntimeContextJS` (`ctx`) Reference

| Method / Property | Description |
|---|---|
| `ctx.player`, `ctx.entity`, `ctx.level`, `ctx.stack`, `ctx.clientSide` | Current bearer, level, stack, and side |
| `ctx.abilityId`, `ctx.stage` (`'start'`/`'tick'`/`'end'`), `ctx.activationType` | Active ability context |
| `ctx.relicLevel`, `ctx.maxLevel`, `ctx.rank`, `ctx.quality`, `ctx.flawless` | Relic progression state |
| `ctx.stat(statId)` / `ctx.stat(abilityId, statId)` / `ctx.stackedStat(...)` | Current scaled (or stacked) stat value |
| `ctx.cooldown`, `ctx.setCooldown(ticks)`, `ctx.addCooldown(ticks)`, `ctx.onCooldown` | Cooldown control |
| `ctx.charge`, `ctx.setCharge(val)`, `ctx.ticking` | Charge & ticking state |
| `ctx.mode` / `ctx.mode(abilityId)` / `ctx.setMode(...)` / `ctx.cycleMode()` | Ability mode control |
| `ctx.addExperience(source, amount)` / `ctx.addExperience(ability, source, amount)` | Grant relic experience |
| `ctx.addMetric(metricId, delta)` / `ctx.getMetric(metricId)` | Statistic metrics |
| `ctx.hasRankModifier(modId)` / `ctx.hasRankModifier(abilityId, modId)` | Check unlocked & enabled rank modifier |
| `ctx.isSynergyUnlocked(id)` / `ctx.synergyStat(id, statId)` | Multi-relic synergy checks |
| `ctx.addAttribute(attrId, amount, op)` / `ctx.addSlot(slotId, count)` | Used inside `attributeModifiers` & `slotModifiers` |

# 自定义遗物 Builder

> **语言切换**：[English](Custom-Relics) | **简体中文**

在 `StartupEvents.registry('item', event => ...)` 中使用以下两种内置类型即可零 Java 代码注册完整遗物：

- **`'relics:relic'`**：Curios 穿戴型遗物（继承 `WearableRelicItem`），默认在 `curios` 容器中生效。
- **`'relics:item'`**：背包 / 手持型遗物（继承 `RelicItem`），默认在 `inventory` 容器中生效。

## 4 项开箱即用的自动化体验

1. **自动注入 Curios 槽位标签**：调用 `.curioSlot('ring', 'charm')` 会自动添加 `curios:<slot>` 标签，无需再单独写 `ServerEvents.tags`。
2. **自动兜底本地化**：`.description(...)`、`.displayName(...)`、`.rankModifier(...)`、`.experienceSource(...)`、`.metric(...)` 与 `.modeText(...)` 会自动写入 `relics.description.<itemPath>.*` 默认翻译键（依然可被资源包语言文件覆盖）。
3. **自动兜底物品贴图**：未调用 `.texture(...)` 且本地无自定义贴图时自动回退至安全的 Relics 贴图，不会出现紫黑格。
4. **跨命名空间技能 / 协同图标**：`.icon('relics:textures/abilities/midnight_mantle/starfall.png')` 可直接复用原版任意遗物技能图标，也支持从 `kubejs:textures/abilities/<itemPath>/<icon>.png` 读取自定义图标。

## 穿戴型自定义遗物完整示例（`startup_scripts`）

```javascript
StartupEvents.registry('item', event => {
  event.create('kubejs:astral_ring', 'relics:relic')
    .displayName('星界指环')
    .description('凝聚星辉的古戒，可释放星辰冲刺并强化持有者移速。')
    .curioSlot('ring')
    .activeContainers(['curios'])
    .leveling(lvl => {
      lvl.scalingModel('additive') // additive / multiplicative_base / exponential / exponential_decay / exponential_saturation / logarithmic / radical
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
      ab.displayName('星界冲刺')
        .description('向前突进 %1$s 格，冷却 %2$s 秒。')
        .icon('relics:textures/abilities/midnight_mantle/starfall.png')
        .requiredLevel(0)
        .requiredRank(0)
        .levelContribution(10)
        .levelWeight(1)
        .rankModifier(2, 'star_shield', '冲刺后额外获得星盾吸收护盾。')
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
        .experienceSource('dash_cast', '每次释放星界冲刺 +10 经验')
        .metric('dashes', '累计冲刺次数', 'int')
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
      ab.displayName('星辉加护')
        .description('佩戴时提升 %1$s%% 移动速度。')
        .icon('relics:textures/abilities/midnight_mantle/constellation.png')
        .requiredLevel(5)
        .modes(['enabled', 'disabled'])
        .modeText('enabled', '已开启', '佩戴时提升 %1$s%% 移动速度。')
        .modeText('disabled', '已关闭', '光环当前已关闭。')
        .stat('speed', st => {
          st.initialValue(0.08, 0.12)
            .targetValue('additive', 0.35)
            .formatPercent(1)
        })
    })
    .synergy('astral_echo', syn => {
      syn.displayName('星界共鸣')
         .description('同时持有时之凝块时触发共鸣，额外强化 %1$s%% 效果。')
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

## 背包 / 手持型遗物示例（`'relics:item'`）

```javascript
StartupEvents.registry('item', event => {
  event.create('kubejs:chrono_charm', 'relics:item')
    .displayName('时之护符')
    .description('手持右键即可激发时间脉冲的便携遗物。')
    .ability('pulse', ab => {
      ab.displayName('时间脉冲')
        .description('释放一次脉冲冲击。')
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

## 运行时回调上下文（`ctx`）常用成员

| 方法 / 属性 | 说明 |
|---|---|
| `ctx.player`, `ctx.entity`, `ctx.level`, `ctx.stack`, `ctx.clientSide` | 当前持有者、维度、物品堆与客户端判定 |
| `ctx.abilityId`, `ctx.stage`（`'start'`/`'tick'`/`'end'`）, `ctx.activationType` | 当前触发的技能 ID、阶段与激活类型 |
| `ctx.relicLevel`, `ctx.maxLevel`, `ctx.rank`, `ctx.quality`, `ctx.flawless` | 遗物当前等级、最大等级、阶位、品质与无瑕状态 |
| `ctx.stat(statId)` / `ctx.stat(abilityId, statId)` / `ctx.stackedStat(...)` | 获取缩放后（或叠层后）的技能数值 |
| `ctx.cooldown`, `ctx.setCooldown(ticks)`, `ctx.addCooldown(ticks)`, `ctx.onCooldown` | 冷却读写 |
| `ctx.charge`, `ctx.setCharge(val)`, `ctx.ticking` | 蓄力值与持续激活状态 |
| `ctx.mode` / `ctx.mode(abilityId)` / `ctx.setMode(...)` / `ctx.cycleMode()` | 模式读取与切换 |
| `ctx.addExperience(source, amount)` / `ctx.addExperience(ability, source, amount)` | 增加遗物经验 |
| `ctx.addMetric(metricId, delta)` / `ctx.getMetric(metricId)` | 统计指标累加与读取 |
| `ctx.hasRankModifier(modId)` / `ctx.hasRankModifier(abilityId, modId)` | 判断阶位词条是否已解锁并启用 |
| `ctx.isSynergyUnlocked(id)` / `ctx.synergyStat(id, statId)` | 多遗物协同羁绊查询 |
| `ctx.addAttribute(attrId, amount, op)` / `ctx.addSlot(slotId, count)` | 在 `attributeModifiers` / `slotModifiers` 中写入动态属性或额外 Curios 槽位 |

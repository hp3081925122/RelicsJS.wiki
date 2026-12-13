# 已有遗物模板与战利品魔改

> **语言切换**：[English](Template-and-Loot-Modification) | **简体中文**

RelicsJS 原生接入 Relics `0.12.x` 的 `ModifyRelicTemplateEvent`、`GatherRelicTemplateCacheKeyEvent` 与 `RelicLootModifier`，无需编写 Mixin 即可在 `server_scripts` 中动态魔改**任意原版或第三方模组遗物**。

## 魔改任意遗物模板（`RelicEvents.modifyTemplate`）

```javascript
RelicEvents.modifyTemplate(event => {
  if (event.itemId === 'relics:ghostly_mantle') {
    event.modifyAbility('fog', ab => {
      ab.requiredLevel(0)
        .modifyStat('duration', st => {
          st.initialValue(12.0, 15.0)
            .targetValue('multiplicative_base', 30.0)
        })
        .clearResearch() // 移除星图研究门槛，或使用 .research(...) 重绘星图
    })

    event.modifyLeveling(lvl => {
      lvl.initialCost(50)
         .step(50)
         .maxRank(7)
    })
  }
})
```

支持的模板改写方法：
- `event.activeContainers(['curios', 'inventory'])`
- `event.modifyLeveling(lvl => ...)`
- `event.modifyLoot(loot => ...)`
- `event.ability(id, ab => ...)` / `event.modifyAbility(id, ab => ...)` / `event.removeAbility(id)`
- `event.synergy(id, syn => ...)` / `event.modifySynergy(id, syn => ...)` / `event.removeSynergy(id)`

## 动态缓存键控制（`RelicEvents.cacheKey`）

Relics 默认按 `(物品, 阶位)` 缓存模板以保证性能。如果你的 `modifyTemplate` 依赖玩家维度、阶段或标签，请配合 `RelicEvents.cacheKey` 添加动态键（或对特定遗物禁用缓存）：

```javascript
RelicEvents.cacheKey(event => {
  if (event.itemId === 'relics:ghostly_mantle' && event.player != null) {
    event.addKey('dimension', event.player.level.dimension.toString())
    // 或者调用 event.disableCache() 每次实时计算
  }
})
```

## 批量修改世界宝箱战利品池（`RelicEvents.modifyLoot`）

在服务端启动与 `/reload` 后自动触发并热更新 `RelicLootModifier` 缓存：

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

可用内置预设名：`wildcard`、`overworld`、`nether_like`、`the_nether`、`end_like`、`the_end`、`desert`、`savanna`、`forest`、`mountain`、`aquatic`、`tropic`、`taiga`、`plains`、`swamp`、`frost`、`cave`、`sculk`、`village`、`bastion`、`mineshaft`。

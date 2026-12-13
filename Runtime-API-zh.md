# 4 个运行时绑定 API

> **语言切换**：[English](Runtime-API) | **简体中文**

RelicsJS 提供 4 个全局运行时工具绑定：`RelicAPI`、`RelicRank`、`RelicLoot`、`RelicRegistry`。

## 1. `RelicAPI`

- **判定与数据对象**：`RelicAPI.isRelic(stack)`、`RelicAPI.getData(entity, stack)`、`RelicAPI.getAbilityData(entity, stack, abilityId)`
- **等级、经验与阶位**：`getLevel`、`getMaxLevel`、`setLevel`、`addLevel`、`getExperience`、`setExperience`、`addExperience(entity, stack, amount)`、`addExperience(entity, stack, abilityId, sourceId, amount)`、`getRank`、`setRank`、`addRank`、`rankup`
- **品质与进度**：`getQuality`、`getProgress`、`isFlawless`
- **技能属性**：`getStatValue`、`getStackedStatValue`、`getStatQuality`、`setStatQuality`、`setStatOverride`、`randomizeStats`
- **冷却与模式**：`getCooldown`、`setCooldown`、`addCooldown`、`getMode`、`setMode`、`cycleMode`
- **解锁、星图与主动释放**：`isAbilityUnlocked`、`isAbilityAvailable`、`setAbilityEnabled`、`isResearched`、`completeResearch`、`resetResearch`、`activateAbility(player, stack, abilityId[, stage])`
- **统计指标与协同**：`addMetric`、`getMetric`、`isSynergyUnlocked`、`getSynergyStatValue`
- **实体容器检索与缓存**：`findRelics(entity, itemId)`、`hasRelic(entity, itemId)`、`clearTemplateCache()`

## 2. `RelicRank`

读写玩家的遗物阶位点（写操作自动同步到客户端）：

- `RelicRank.getPoints(player, itemId)`
- `RelicRank.setPoints(player, itemId, amount)`
- `RelicRank.addPoints(player, itemId, delta)`

## 3. `RelicLoot`

- `RelicLoot.preset(name)` — 获取指定预设名的 `LootEntry` 副本
- `RelicLoot.getPresetNames()` — 列出全部内置预设名
- `RelicLoot.getCachedEntryCount()` — 查询当前生效的宝箱战利品缓存条目总数
- `RelicLoot.refreshCache(itemId)` / `RelicLoot.refreshAll()` — 热刷新指定或全部遗物的宝箱战利品缓存

## 4. `RelicRegistry`

- `RelicRegistry.getAllRelics()` — 列出所有已注册遗物物品 ID
- `RelicRegistry.getScalingModels()` — 列出所有已注册数值缩放模型 ID
- `RelicRegistry.getContainers()` — 列出所有已注册遗物生效容器 ID（`relics:curios`、`relics:inventory`、`relics:hands` 等）
- `RelicRegistry.getAbilities(itemId)` — 列出指定遗物的全部技能 ID
- `RelicRegistry.getSynergies(itemId)` — 列出指定遗物的全部协同羁绊 ID

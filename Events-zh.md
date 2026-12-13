# 12 组生命周期事件（`RelicEvents`）

> **语言切换**：[English](Events) | **简体中文**

全部事件位于 `RelicEvents`（`server_scripts`），未注册监听时零额外开销。

| 事件名 | 可取消 | 核心属性与方法 |
|---|:---:|---|
| `RelicEvents.modifyTemplate` | 否 | `itemId`、`stack`、`bearer`、`player`、`modifyAbility`、`modifyLeveling`、`modifyLoot`、`modifySynergy`、`setTemplate` |
| `RelicEvents.cacheKey` | 否 | `itemId`、`stack`、`bearer`、`player`、`addKey(id, value)`、`disableCache()` |
| `RelicEvents.modifyLoot` | 否 | `clear(id)`、`addPreset(id, preset[, weight])`、`addEntry(id, builder)`、`modify(id, builder)` |
| `RelicEvents.experienceChange` | **是** | `itemId`、`stack`、`bearer`、`player`、`ability`、`experienceSource`、`setExperienceSource(s)`、`delta`、`setDelta(d)` |
| `RelicEvents.levelChange` | **是** | `itemId`、`stack`、`bearer`、`player`、`delta`、`setDelta(n)` |
| `RelicEvents.abilityModeSwitch` | **是** | `itemId`、`stack`、`bearer`、`player`、`ability`、`fromMode`、`toMode` |
| `RelicEvents.synergyModeSwitch` | **是** | `itemId`、`stack`、`bearer`、`player`、`synergy`、`fromMode`、`toMode` |
| `RelicEvents.researchChange` | 否 | `player` |
| `RelicEvents.abilityActivate` | **是** | `itemId`、`stack`、`player`、`ability`、`activationType`、`stage`、`getStat(statId)` |
| `RelicEvents.reroll` | **是** | `itemId`、`stack`、`player`、`ability`、`xpCost`、`setXpCost(n)` |
| `RelicEvents.rankup` | **是** | `itemId`、`stack`、`player`、`currentRank`、`xpCost`、`setXpCost(n)`、`rankPointCost`、`setRankPointCost(n)`、`rankDelta`、`setRankDelta(n)` |
| `RelicEvents.dismantle` | **是** | `itemId`、`stack`、`player`、`rank`、`rewardPoints`、`setRewardPoints(n)` |

## 脚本示例（`server_scripts`）

```javascript
// 全服遗物双倍经验
RelicEvents.experienceChange(event => {
  event.setDelta(event.delta * 2)
})

// 在末地禁用某主动遗物技能
RelicEvents.abilityActivate(event => {
  if (event.player.level.dimension.toString() === 'minecraft:the_end' && event.ability === 'star_dash') {
    event.cancel()
  }
})

// 重随消耗打折、拆解双倍阶位点
RelicEvents.reroll(event => {
  event.setXpCost(Math.floor(event.xpCost * 0.5))
})

RelicEvents.dismantle(event => {
  event.setRewardPoints(event.rewardPoints * 2)
})
```

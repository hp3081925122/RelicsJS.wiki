# 12 Lifecycle Events (`RelicEvents`)

> **Language**: **English** | [简体中文](Events-zh)

All events belong to `RelicEvents` (server scripts) and have zero runtime overhead when no listener is registered.

| Event | Cancellable | Key Properties & Methods |
|---|:---:|---|
| `RelicEvents.modifyTemplate` | No | `itemId`, `stack`, `bearer`, `player`, `modifyAbility`, `modifyLeveling`, `modifyLoot`, `modifySynergy`, `setTemplate` |
| `RelicEvents.cacheKey` | No | `itemId`, `stack`, `bearer`, `player`, `addKey(id, value)`, `disableCache()` |
| `RelicEvents.modifyLoot` | No | `clear(id)`, `addPreset(id, preset[, weight])`, `addEntry(id, builder)`, `modify(id, builder)` |
| `RelicEvents.experienceChange` | **Yes** | `itemId`, `stack`, `bearer`, `player`, `ability`, `experienceSource`, `setExperienceSource(s)`, `delta`, `setDelta(d)` |
| `RelicEvents.levelChange` | **Yes** | `itemId`, `stack`, `bearer`, `player`, `delta`, `setDelta(n)` |
| `RelicEvents.abilityModeSwitch` | **Yes** | `itemId`, `stack`, `bearer`, `player`, `ability`, `fromMode`, `toMode` |
| `RelicEvents.synergyModeSwitch` | **Yes** | `itemId`, `stack`, `bearer`, `player`, `synergy`, `fromMode`, `toMode` |
| `RelicEvents.researchChange` | No | `player` |
| `RelicEvents.abilityActivate` | **Yes** | `itemId`, `stack`, `player`, `ability`, `activationType`, `stage`, `getStat(statId)` |
| `RelicEvents.reroll` | **Yes** | `itemId`, `stack`, `player`, `ability`, `xpCost`, `setXpCost(n)` |
| `RelicEvents.rankup` | **Yes** | `itemId`, `stack`, `player`, `currentRank`, `xpCost`, `setXpCost(n)`, `rankPointCost`, `setRankPointCost(n)`, `rankDelta`, `setRankDelta(n)` |
| `RelicEvents.dismantle` | **Yes** | `itemId`, `stack`, `player`, `rank`, `rewardPoints`, `setRewardPoints(n)` |

## Example (`server_scripts`)

```javascript
// Double relic XP gain for all relics
RelicEvents.experienceChange(event => {
  event.setDelta(event.delta * 2)
})

// Block active relic abilities inside a restricted dimension
RelicEvents.abilityActivate(event => {
  if (event.player.level.dimension.toString() === 'minecraft:the_end' && event.ability === 'star_dash') {
    event.cancel()
  }
})

// Discount reroll XP cost and customize rankup/dismantle rewards
RelicEvents.reroll(event => {
  event.setXpCost(Math.floor(event.xpCost * 0.5))
})

RelicEvents.dismantle(event => {
  event.setRewardPoints(event.rewardPoints * 2)
})
```

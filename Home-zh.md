# RelicsJS 中文文档

> **语言切换**：[English](Home) | **简体中文**

**RelicsJS** 是面向 **Relics（遗物，`0.12.x`，Minecraft `1.21.1` NeoForge）** 的全功能 **KubeJS 7** 附属模组，让整合包作者**无需编写 Java 代码**即可用 JS 打造完整自定义遗物，并深度魔改原版及第三方模组的所有遗物。

## 支持版本

| Minecraft | 加载器 | 目标 Relics 版本 | KubeJS |
|---|---|---|---|
| `1.21.1` | NeoForge | `0.12.13+`（依赖 `OctoLib` + `Curios`） | KubeJS 7 |
| `1.20.1` | Forge | `0.8.0.13+`（依赖 `OctoLib` + `Curios`） | KubeJS 6 |

## 文档导航

- [**自定义遗物 Builder（`relics:relic` / `relics:item`）**](Custom-Relics-zh) — 零 Java 代码创建 Curios 穿戴型与背包/手持型遗物：技能、属性成长曲线、主动/开关/蓄力/模式切换、星图研究、多遗物协同羁绊、宝箱掉落、动态属性与额外饰品槽。
- [**已有遗物模板与战利品魔改**](Template-and-Loot-Modification-zh) — 使用 `RelicEvents.modifyTemplate`、`RelicEvents.cacheKey` 与 `RelicEvents.modifyLoot` 无侵入魔改原版及第三方遗物。
- [**12 组生命周期事件（`RelicEvents`）**](Events-zh) — 经验、等级、模式切换、研究变化、主动技能拦截、重随、升阶与拆解完整参考。
- [**4 个运行时绑定 API**](Runtime-API-zh) — `RelicAPI`、`RelicRank`、`RelicLoot`、`RelicRegistry` 全方法速查。

## 相关链接

- **GitHub 源码仓库**：https://github.com/hp3081925122/RelicsJS
- **CurseForge 页面**：https://www.curseforge.com/minecraft/mc-mods/relicsjs
- **开源协议**：MIT License

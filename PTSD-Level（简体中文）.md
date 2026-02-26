# 语言：| [English](url) | > 简体中文 < |

PTSDLevel用于解释玩家对于某事物的PTSD等级

如果你不知道什么是PTSD等级，可以查看这篇玩家攻略：[MC百科页面](https://www.mcmod.cn/post/6000.html)

## 各字段描述

- `LATENT`，潜伏
- `MILD`，轻度
- `MODERATE`，中度
- `SEVERE`，严重
- `EXTREME`，极重
- `CLEAR`，未患有PTSD

## 推荐的获取方式

``` java
PTSDLevel ptsdLevel = PTSDLevel.from(player, ptsdId);
```
``` java
PTSDLevel ptsdLevel = PTSDHelper.getPTSDLevel(player, ptsdId);
```

## 实用方法

- `getLevel()`，获取用整数表示的PTSD等级
- `isLatent()`，判断是否是潜伏期
- `hasSymptoms()`，判断是否会产生躯体化症状
- `isExtreme()`，判断是否是极重等级
- `willPanting()`，判断是否会导致喘气（听到喘息声）
- `willHeartBeat()`，判断是否会导致心跳加速、加深（听到心跳声）
- `willTinnitus()`，判断是否会导致耳鸣
- `willPhonism()`，判断是否会导致幻听
- `willPhotism()`，判断是否会导致幻视
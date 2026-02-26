# 语言：| [English](url) | > 简体中文 < |

EmotionLevel用于解释玩家的情绪等级

## 各字段描述
- `HIGH_UNDEFINED`，高未定义
- `EXCITED`，激动
- `PLEASED`，喜悦
- `SLIGHTLY_PLEASED`，略喜悦
- `CALM`，平静
- `SLIGHTLY_SAD`，略悲伤
- `SAD`，悲伤
- `DESPAIR`，绝望
- `LOW_UNDEFINED`，低未定义

## 推荐的获取方式

``` java
EmotionLevel emotionLevel = EmotionLevel.from(player);
```
``` java
EmotionLevel emotionLevel = EmotionHelper.getEmotionLevel(player)
```

## 实用方法

- `getLevel()`，获取情绪等级的整数等级
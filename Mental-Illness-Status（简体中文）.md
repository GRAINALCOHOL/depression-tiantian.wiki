# 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Status-(English)) | > 简体中文 < |

MentalIllnessStatus用于解释玩家的患病情况

## 各字段描述

- `HEALTHY`，健康的
- `MILD_DEPRESSION`，轻度抑郁症
- `MODERATE_DEPRESSION`，中度抑郁症
- `MAJOR_DEPRESSIVE_DISORDER`，重度抑郁障碍
- `BIPOLAR_DISORDER`，双相情感障碍/躁郁症（无法区分）
- `NONE`，无（在程序出现问题时返回）

## 推荐的获取方式

``` java
MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(player);
```
``` java
MentalStstus mentalStatus = Registry.mentalStatus.get(player.getUuid());

MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(mentalStatus.getMentalHealthId());
```

## 实用方法

- `getSeverity()`，获取严重程度
- `isHealthierThan(MentalIllnessStatus)`，判断这个是否比另外一个更健康
- `isSickerThan(MentalIllnessStatus)`，判断这个是否比另外一个更严重
- `isBipolarDisorder()`，判断是否患双相情感障碍
- `isHealthy()`，判断是否健康
- `isPatient()`，判断是否患病
- `isSeverelyIll()`，判断是否是重病
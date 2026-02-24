# 语言：| [English](url) | [简体中文](url) |

此页面用于本模组概念消歧义。

# 关于MentalHealthStatus和MentalIllnessStatus

## MentalHealthStatus

MentalHealthStatus以当前发作相为分类标准，关注点是表现而不是医学定义

### 各字段描述

- `HEALTHY`，健康的
- `MILD_DEPRESSION`，轻度抑郁
- `MODERATE_DEPRESSION`，中度抑郁
- `MAJOR_DEPRESSION`，重度抑郁（包括重度抑郁障碍和双相情感障碍的抑郁相）
- `MANIC_PHASE`，躁狂相
- `NONE`，无（在程序出现问题时返回）

### 推荐的获取方式

``` java
MentalHealthStatus mentalHealthStatus = MentalHealthStatus.from(player);
```

## MentalIllnessStatus

MentalIllnessStatus以医学诊断为分类表准，关注点是医学定义而不是表现

### 各字段描述

- `HEALTHY`，健康的
- `MILD_DEPRESSION`，轻度抑郁症
- `MODERATE_DEPRESSION`，中度抑郁症
- `MAJOR_DEPRESSIVE_DISORDER`，重度抑郁障碍
- `BIPOLAR_DISORDER`，双相情感障碍/躁郁症（无法区分）
- `NONE`，无（在程序出现问题时返回）

### 推荐的获取方式

``` java
MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(player);
```
``` java
MentalStstus mentalStatus = Registry.mentalStatus.get(player.getUuid());

MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(mentalStatus.getMentalHealthId());
```
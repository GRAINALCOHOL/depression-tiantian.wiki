# 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Status-(English)) | > 简体中文 < |

MentalHealthStatus用于解释玩家的精神健康状态

## 各字段描述

- `HEALTHY`，健康的
- `MILD_DEPRESSION`，轻度抑郁
- `MODERATE_DEPRESSION`，中度抑郁
- `MAJOR_DEPRESSION`，重度抑郁（包括重度抑郁障碍和双相情感障碍的抑郁相）
- `MANIC_PHASE`，躁狂相
- `NONE`，无（在程序出现问题时返回）

## 推荐的获取方式

``` java
MentalHealthStatus mentalHealthStatus = MentalHealthStatus.from(player);
```

## 实用方法

- `getSeverity()`，获取严重程度
- `isHealthierThan(MentalHealthStatus)`，判断这个是否比另外一个更健康
- `isSickerThan(MentalHealthStatus)`，判断这个是否比另外一个更严重
- `isMania()`，判断是否处于躁狂相
- `isDepressed()`，判断是否处于抑郁状态
- `isHealthy()`，判断是否健康
- `isSick()`，判断是否不健康
- `isSeverelyIll()`，判断是否是重病
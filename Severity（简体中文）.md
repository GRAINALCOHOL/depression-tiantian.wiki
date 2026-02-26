# 语言：| [English](url) | > 简体中文 < |

Severity用于解释某一患病情况、健康状态或PTSD的严重程度

## 各字段描述

- `HEALTHY`，健康的
- `MILD`，轻度的
- `MODERATE`，中度的
- `SEVERE`，重度的
- `NONE`，无（在程序出现问题时返回）

## 推荐的获取方式

``` java
// 默认通过MentalIllnessStatus解析严重程度
Severity severity = Severity.from(player);
```
``` java
// 通过PTSD等级解析
PTSDLevel ptsdLevel = PTSDLevel.from(player, ptsdId);
Severity severity = Severity.from(ptsdLevel);
```

## 实用方法

- `getLevel()`，获取用整数表示的严重程度
- `isSeverelyIll()`，判断是否是重病
- `isHealthierThan(Severity)`，判断这个是否比另外一个更健康
- `isHealthierThan(Severity)`，判断这个是否比另外一个更严重
# 语言：| [English](url) | > 简体中文 < |

## 什么是包装类？

包装类包括以下枚举：
- `EmotionLevel`，情绪等级
- `MentalHealthStatus`，精神健康状态
- `MentalIllnessStatus`，患精神疾病状态
- `PTSDLevel`，PTSD等级
- `Severity`，严重程度

关于MentalHealthStatus和MentalIllnessStatus的区别，请参考该页面：

语言：| [English](url) | [简体中文](url) |

包装类是用于简化Depression API的使用难度的，可以让使用者不关心那些魔法值。

## 如何使用？

比如当你想要检查玩家是否处于躁狂相，使用原版API，你需要这样写：
``` java
MentalStstus mentalStatus = Registry.mentalStatus.get(player.getUuid());

if (mentalStatus.getMentalHealthId() == 4 && mentalStatus.isMania()) {
    // 玩家处于躁狂相
}
```

使用包装类只需要：
``` java
if (MentalHealthStatus.from(player).isMania()) {
    // 玩家处于躁狂相
}
```

## 包装类分类：

- 情绪等级
  - 语言：| [English](url) | [简体中文](url) |
- 精神健康状态
  - 语言：| [English](url) | [简体中文](url) |
- 患精神疾病状态
  - 语言：| [English](url) | [简体中文](url) |
- PTSD等级
  - 语言：| [English](url) | [简体中文](url) |
- 严重程度
  - 语言：| [English](url) | [简体中文](url) |
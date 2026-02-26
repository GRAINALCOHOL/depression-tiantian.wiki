# 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Wrapper-Classes-(English)) | > 简体中文 < |

## 什么是包装类？

包装类包括以下枚举：
- `EmotionLevel`，情绪等级
- `MentalHealthStatus`，精神健康状态
- `MentalIllnessStatus`，患精神疾病状态
- `PTSDLevel`，PTSD等级
- `Severity`，严重程度

关于MentalHealthStatus和MentalIllnessStatus的区别，请参考该页面：

语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Disambiguation-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Disambiguation%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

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
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Level-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Level%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- 精神健康状态
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Status-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Status%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- 患精神疾病状态
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Status-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Status%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- PTSD等级
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Level-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Level%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- 严重程度
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Severity-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Severity%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
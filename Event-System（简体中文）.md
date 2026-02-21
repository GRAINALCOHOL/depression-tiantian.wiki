# 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Event-Syetem-(English)) | > 简体中文 < |

## 如何使用？

不可取消事件：
``` java
MentalIllnessEvent.MENTAL_HEALTH_CHANGED_EVENT.register((player, lastTickStatus, currentStatus) -> {
    // 当患病状态改变时
    // 在这里执行你的逻辑
})
```

允许取消事件：
``` java
PTSDEvent.PTSD_TRIGGERED_EVENT.register((player, onsetLevel， distance) -> {
    // 当PTSD即将触发时
    // 在这里执行你对逻辑
    return EventResult.FALSE; // 返回FALSE将取消此次PTSD触发
})
```

## 事件分类

- 情绪事件
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- 精神健康状态事件
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- 精神疾病状态事件
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- PTSD事件
  - 语言：| [English](urlhttps://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- 躯体化症状事件
  - 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Symptom-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Symptom-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
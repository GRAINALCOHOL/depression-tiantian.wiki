# 使用事件系统实现你的功能

### 语言：| [English](url) | > 简体中文 < |

## 💦如何使用？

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
  - 语言：| [English](url) | [简体中文](url) |
- 精神健康状态事件
  - 语言：| [English](url) | [简体中文](url) |
- 精神疾病状态事件
  - 语言：| [English](url) | [简体中文](url) |
- PTSD事件
  - 语言：| [English](url) | [简体中文](url) |
- 躯体化症状事件
  - 语言：| [English](url) | [简体中文](url) |
# Language: | > English <| [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Event-System%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

## How to Use?

Non-cancelable events:
``` java
MentalIllnessEvent.MENTAL_ILLNESS_STATUS_CHANGED_EVENT.register((player, lastTickStatus, currentStatus) -> {
    // When mental illness status changes
    // Execute your logic here
})
```

Cancelable events:
``` java
PTSDEvent.PTSD_TRIGGERED_EVENT.register((player, onsetLevel, distance) -> {
    // When PTSD is about to be triggered
    // Execute your logic here
    return EventResult.FALSE; // Returning FALSE will cancel this PTSD trigger
})
```

## Event Categories

- Emotion Events
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- Mental Health Status Events
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- Mental Illness Status Events
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- PTSD Events
  - Language: | [English](urlhttps://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- Symptom Events
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Symptom-Event-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Symptom-Event%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
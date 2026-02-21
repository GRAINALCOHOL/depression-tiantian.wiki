# Language: | [English](url) | > 简体中文 < |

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
  - Language: | [English](url) | [简体中文](url) |
- Mental Health State Events
  - Language: | [English](url) | [简体中文](url) |
- Mental Illness State Events
  - Language: | [English](url) | [简体中文](url) |
- PTSD Events
  - Language: | [English](url) | [简体中文](url) |
- Somatization Symptom Events
  - Language: | [English](url) | [简体中文](url) |
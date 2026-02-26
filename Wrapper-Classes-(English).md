# Language: | > English < | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Wrapper-Classes%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

## What are Wrapper Classes?

Wrapper classes include the following enums:
- `EmotionLevel` - Emotion level
- `MentalHealthStatus` - Mental health status
- `MentalIllnessStatus` - Mental illness status
- `PTSDLevel` - PTSD level
- `Severity` - Severity level

For the difference between MentalHealthStatus and MentalIllnessStatus, please refer to this page:

Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Disambiguation-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Disambiguation%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

Wrapper classes are designed to simplify the usage of the Depression API, allowing users to avoid dealing with magic values.

## How to Use?

For example, when you want to check if a player is in manic phase, using the vanilla API you would need to write:
``` java
MentalStatus mentalStatus = Registry.mentalStatus.get(player.getUuid());

if (mentalStatus.getMentalHealthId() == 4 && mentalStatus.isMania()) {
    // Player is in manic phase
}
```

Using wrapper classes, you only need:
``` java
if (MentalHealthStatus.from(player).isMania()) {
    // Player is in manic phase
}
```

## Wrapper Classes Categories:

- Emotion Level
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Level-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Emotion-Level%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- Mental Health Status
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Status-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Status%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- Mental Illness Status
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Status-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Status%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- PTSD Level
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Level-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/PTSD-Level%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
- Severity
  - Language: | [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Severity-(English)) | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Severity%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |
# Language: | > English < | [简体中文](url) |

## What are Wrapper Classes?

Wrapper classes include the following enums:
- `EmotionLevel` - Emotion level
- `MentalHealthStatus` - Mental health status
- `MentalIllnessStatus` - Mental illness status
- `PTSDLevel` - PTSD level
- `Severity` - Severity level

For the difference between MentalHealthStatus and MentalIllnessStatus, please refer to this page:

Language: | [English](url) | [简体中文](url) |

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
  - Language: | [English](url) | [简体中文](url) |
- Mental Health Status
  - Language: | [English](url) | [简体中文](url) |
- Mental Illness Status
  - Language: | [English](url) | [简体中文](url) |
- PTSD Level
  - Language: | [English](url) | [简体中文](url) |
- Severity
  - Language: | [English](url) | [简体中文](url) |
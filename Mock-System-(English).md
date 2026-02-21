# Language: | > English < | [简体中文](url) |

## What are Mock Classes?

Mock classes are classes used to imitate specified classes, allowing you to mimic the behavior of the original object without polluting its state.

## How to Use?

Taking `MockMentalStatus` as an example:
``` java
MentalStatus mentalStatus = MentalHealthHelper.getMentalStatus(serverPlayerEntity);
MockMentalStatus mock = new MockMentalStatus(mentalStatus);

double healAmount = mock.mentalHeal("some_reason", 5.0);
// Gets the recovery amount, but won't actually heal
```

## Mock Classes Categories

- MockMentalStatus
  - Language: | [English](url) | [简体中文](url) |
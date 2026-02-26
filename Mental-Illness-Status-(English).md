# Language: | > English < | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Illness-Status%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

MentalIllnessStatus is used to interpret the player's illness status

## Field Descriptions

- `HEALTHY` - Healthy
- `MILD_DEPRESSION` - Mild depressive disorder
- `MODERATE_DEPRESSION` - Moderate depressive disorder
- `MAJOR_DEPRESSIVE_DISORDER` - Major depressive disorder
- `BIPOLAR_DISORDER` - Bipolar disorder (Unable to distinguish between depressive and manic phases)
- `NONE` - None (returned when program encounters issues)

## Recommended Usage

``` java
MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(player);
```
``` java
MentalStatus mentalStatus = Registry.mentalStatus.get(player.getUuid());

MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(mentalStatus.getMentalHealthId());
```

## Utility Methods

- `getSeverity()` - Gets the severity level
- `isHealthierThan(MentalIllnessStatus)` - Determines if this one is healthier than another
- `isSickerThan(MentalIllnessStatus)` - Determines if this one is more severe than another
- `isBipolarDisorder()` - Determines if it has bipolar disorder
- `isHealthy()` - Determines if it is healthy
- `isPatient()` - Determines if it is ill
- `isSeverelyIll()` - Determines if it's a severe illness
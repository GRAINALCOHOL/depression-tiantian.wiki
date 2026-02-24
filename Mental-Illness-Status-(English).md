# Language: | > English < | [简体中文](url) |

## MentalIllnessStatus

MentalIllnessStatus is used to interpret the player's illness status

### Field Descriptions

- `HEALTHY` - Healthy
- `MILD_DEPRESSION` - Mild depressive disorder
- `MODERATE_DEPRESSION` - Moderate depressive disorder
- `MAJOR_DEPRESSIVE_DISORDER` - Major depressive disorder
- `BIPOLAR_DISORDER` - Bipolar disorder (Unable to distinguish between depressive and manic phases)
- `NONE` - None (returned when program encounters issues)

### Recommended Usage

``` java
MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(player);
```
``` java
MentalStatus mentalStatus = Registry.mentalStatus.get(player.getUuid());

MentalIllnessStatus mentalIllnessStatus = MentalIllnessStatus.from(mentalStatus.getMentalHealthId());
```

### Utility Methods

- `getSeverity()` - Gets the severity level
- `isHealthierThan(MentalIllnessStatus)` - Determines if another illness is healthier than this one
- `isSickerThan(MentalIllnessStatus)` - Determines if another illness is more severe than this one
- `isBipolarDisorder()` - Determines if the player has bipolar disorder
- `isHealthy()` - Determines if the player is healthy
- `isPatient()` - Determines if the player is ill
- `isSeverelyIll()` - Determines if the player's current illness is severe
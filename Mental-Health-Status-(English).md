# Language: | > English < | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Mental-Health-Status%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

MentalHealthStatus is used to interpret the player's mental health state

## Field Descriptions

- `HEALTHY` - Healthy
- `MILD_DEPRESSION` - Mild depression
- `MODERATE_DEPRESSION` - Moderate depression
- `MAJOR_DEPRESSION` - Major depression (includes both major depressive disorder and the depressive phase of bipolar disorder)
- `MANIC_PHASE` - Manic phase
- `NONE` - None (returned when program encounters issues)

## Recommended Usage

``` java
MentalHealthStatus mentalHealthStatus = MentalHealthStatus.from(player);
```

## Utility Methods

- `getSeverity()` - Gets the severity level
- `isHealthierThan(MentalHealthStatus)` - Determines if this is healthier than another one
- `isSickerThan(MentalHealthStatus)` - Determines if this is more severe than another one
- `isMania()` - Determines if the player is in manic phase
- `isDepressed()` - Determines if it is in a depressed state
- `isHealthy()` - Determines if it is healthy
- `isSick()` - Determines if it is unhealthy
- `isSeverelyIll()` - Determines if it's a severe illness
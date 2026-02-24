# Language: | > English < | [简体中文](url) |

## MentalHealthStatus

MentalHealthStatus is used to interpret the player's mental health state

### Field Descriptions

- `HEALTHY` - Healthy
- `MILD_DEPRESSION` - Mild depression
- `MODERATE_DEPRESSION` - Moderate depression
- `MAJOR_DEPRESSION` - Major depression (includes both major depressive disorder and the depressive phase of bipolar disorder)
- `MANIC_PHASE` - Manic phase
- `NONE` - None (returned when program encounters issues)

### Recommended Usage

``` java
MentalHealthStatus mentalHealthStatus = MentalHealthStatus.from(player);
```

### Utility Methods

- `getSeverity()` - Gets the severity level
- `isHealthierThan(MentalHealthStatus)` - Determines if another state is healthier than this one
- `isSickerThan(MentalHealthStatus)` - Determines if another state is more severe than this one
- `isMania()` - Determines if the player is in manic phase
- `isDepressed()` - Determines if the player is in a depressed state
- `isHealthy()` - Determines if the player is healthy
- `isSick()` - Determines if the player is unhealthy
- `isSeverelyIll()` - Determines if the player's current state is severe
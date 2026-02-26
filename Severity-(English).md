# Language: | > English < | [简体中文](url) |

Severity is used to interpret the severity level of an illness, health status, or PTSD

## Field Descriptions

- `HEALTHY` - Healthy
- `MILD` - Mild
- `MODERATE` - Moderate
- `SEVERE` - Severe
- `NONE` - None (returned when program encounters issues)

## Recommended Usage

``` java
// Default parsing severity through MentalIllnessStatus
Severity severity = Severity.from(player);
```
``` java
// Parsing through PTSD level
PTSDLevel ptsdLevel = PTSDLevel.from(player, ptsdId);
Severity severity = Severity.from(ptsdLevel);
```

## Utility Methods

- `getLevel()` - Gets the severity level as an integer
- `isSeverelyIll()` - Determines if it's a severe illness
- `isHealthierThan(Severity)` - Determines if this one is healthier than another
- `isSickerThan(Severity)` - Determines if this one is more severe than another
# Language: | [English](url) | [简体中文](url) |

This page is for disambiguation of concepts in this mod.

# About MentalHealthStatus and MentalIllnessStatus

## MentalHealthStatus

MentalHealthStatus uses the current episode phase as its classification standard, focusing on presentation rather than medical definition.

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

## MentalIllnessStatus

MentalIllnessStatus uses medical diagnosis as its classification standard, focusing on medical definition rather than presentation.

### Field Descriptions

- `HEALTHY` - Healthy
- `MILD_DEPRESSION` - Mild depression
- `MODERATE_DEPRESSION` - Moderate depression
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
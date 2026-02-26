# Language: | > English < | [简体中文](url) |

EmotionLevel is used to interpret the player's emotion level

## Field Descriptions
- `HIGH_UNDEFINED` - High Undefined
- `EXCITED` - Excited
- `PLEASED` - Pleased
- `SLIGHTLY_PLEASED` - Slightly Pleased
- `CALM` - Calm
- `SLIGHTLY_SAD` - Slightly Sad
- `SAD` - Sad
- `DESPAIR` - Despair
- `LOW_UNDEFINED` - Low Undefined

## Recommended Usage

``` java
EmotionLevel emotionLevel = EmotionLevel.from(player);
```
``` java
EmotionLevel emotionLevel = EmotionHelper.getEmotionLevel(player)
```

## Utility Methods

- `getLevel()` - Gets the integer level of the emotion level
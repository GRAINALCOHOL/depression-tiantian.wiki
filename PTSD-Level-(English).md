# Language: | > English < | [简体中文](url) |

PTSDLevel is used to interpret the player's PTSD level for a specific thing

If you don't know what PTSD levels are, you can check this player guide: [MCMOD page](https://www.mcmod.cn/post/6000.html)

## Field Descriptions

- `LATENT` - Latent
- `MILD` - Mild
- `MODERATE` - Moderate
- `SEVERE` - Severe
- `EXTREME` - Extreme
- `CLEAR` - No PTSD

## Recommended Usage

``` java
PTSDLevel ptsdLevel = PTSDLevel.from(player, ptsdId);
```
``` java
PTSDLevel ptsdLevel = PTSDHelper.getPTSDLevel(player, ptsdId);
```

## Utility Methods

- `getLevel()` - Gets the PTSD level as an integer
- `isLatent()` - Determines if it's in the latent stage
- `hasSymptoms()` - Determines if it causes somatization symptoms
- `isExtreme()` - Determines if it's at the extreme level
- `willPanting()` - Determines if it causes panting (hearing gasping sounds)
- `willHeartBeat()` - Determines if it causes accelerated and deepened heartbeat (hearing heartbeats)
- `willTinnitus()` - Determines if it causes tinnitus
- `willPhonism()` - Determines if it causes auditory hallucinations
- `willPhotism()` - Determines if it causes visual hallucinations
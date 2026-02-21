# Language: | > English < | [简体中文](url) |

## PTSD Triggered Event

Instance: `PTSDEvent.PTSD_TRIGGERED_EVENT`

Parameters:
- `player` - The player
- `onsetLevel` - PTSD onset level
- `distance` - Distance between the entity triggering PTSD and the player, in blocks (meters)

Cancelable: Yes

Description: Triggered when PTSD occurs

## PTSD Photism Event

Instance: `PTSDEvent.PTSD_PHOTISM_EVENT`

Parameters:
- `player` - The player
- `photismId` - The ID of the triggered photism

Cancelable: Yes

Description: Triggered when a PTSD photism is triggered

## PTSD Disperse Event

Instance: `PTSDEvent.PTSD_DISPERSE_EVENT`

Parameters:
- `player` - The player
- `ptsdId` - The ID of the dispersed PTSD

Cancelable: No

Description: Triggered when PTSD disperses

## PTSD Remission Event

Instance: `PTSDEvent.PTSD_REMISSION_EVENT`

Parameters:
- `player` - The player
- `ptsdId` - The ID of the remitted PTSD
- `currentLevel` - The PTSD level after remission

Cancelable: No

Description: Triggered when PTSD goes into remission

## PTSD Formation Event

Instance: `PTSDEvent.PTSD_FORM_EVENT`

Parameters:
- `player` - The player
- `formId` - The ID of the formed PTSD
- `currentLevel` - The PTSD level after formation

Cancelable: Yes

Description: Triggered when PTSD is formed

## PTSD Level Changed Event

Instance: `PTSDEvent.PTSD_LEVEL_CHANGED_EVENT`

Parameters:
- `player` - The player
- `ptsdId` - The ID of the PTSD
- `lastLevel` - The PTSD level before the change
- `currentLevel` - The PTSD level after the change

Cancelable: No

Description: Triggered when the PTSD level changes
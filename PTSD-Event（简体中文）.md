# 语言：| [English](url) | > 简体中文 < |

## PTSD发作事件

实例：`PTSDEvent.PTSD_TRIGGERED_EVENT`

形参：
- `player` 玩家
- `onsetLevel` PTSD发作等级
- `distance` 触发PTSD的实体与玩家之间的距离，单位为方块（米）

取消：支持

描述：当PTSD发作时触发该事件

## PTSD幻视触发事件

实例：`PTSDEvent.PTSD_PHOTISM_EVENT`

形参：
- `player` 玩家
- `photismId` 触发的幻视的ID

取消：支持

描述：当PTSD幻视触发时触发该事件

## PTSD消散事件

实例：`PTSDEvent.PTSD_DISPERSE_EVENT`

形参：
- `player` 玩家
- `ptsdId` 消散的PTSD的id

取消：不支持

描述：当PTSD消散时触发该事件

## PTSD缓解事件

实例：`PTSDEvent.PTSD_REMISSION_EVENT`

形参：
- `player` 玩家
- `ptsdId` 缓解的PTSD的id
- `currentLevel` 缓解后的PTSD等级

取消：不支持

描述：当PTSD缓解时触发该事件

## PTSD形成事件

实例：`PTSDEvent.PTSD_FORM_EVENT`

形参：
- `player` 玩家
- `formId` 形成的PTSD的id
- `currentLevel` 形成后的PTSD等级

取消：支持

描述：当PTSD形成时触发该事件

## PTSD等级变化事件

实例：`PTSDEvent.PTSD_LEVEL_CHANGED_EVENT`

形参：
- `player` 玩家
- `ptsdId` PTSD的id
- `lastLevel` 改变前的PTSD等级
- `currentLevel` 改变后的PTSD等级

取消：不支持

描述：当PTSD等级发生变化时触发该事件
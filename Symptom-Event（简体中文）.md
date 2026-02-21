# 语言：| [English](url) | > 简体中文 < |

## 触发厌食症事件

实例：`SymptomEvent.ANOREXIA_TRIGGERED`

形参：
- `player` 玩家
- `mentalHealthStatus` 精神健康状态

取消：支持

描述：当触发厌食症时触发该事件

## 打断进食事件

实例：`SymptomEvent.INTERRUPT_EATING`

形参：
- `player` 玩家
- `mentalHealthStatus` 精神健康状态

取消：支持

描述：当进食被厌食症打断时触发该事件

## 精神疲劳触发事件

实例：`SymptomEvent.MENTAL_FATIGUE_EVENT`

形参：`player` 玩家

取消：支持

描述：当精神疲劳触发时触发该事件

## 闭眼事件

实例：`SymptomEvent.CLOSE_EYES_EVENT`

形参：
- `player` 玩家
- `causedBySleepinessStatusEffect` 本次闭眼是否由困倦状态效果触发

取消：支持

描述：当闭眼时触发该事件

## 简化的闭眼事件

实例：`SymptomEvent.SIMPLE_CLOSE_EYES_EVENT`

形参：`player` 玩家

取消：支持

描述：当简化的闭眼事件触发时触发该事件

## 睁眼事件

实例：`SymptomEvent.OPEN_EYES_EVENT`

形参：`player` 玩家

取消：不支持

描述：当睁眼时触发该事件

## 失眠事件

实例：`SymptomEvent.INSOMNIA_EVENT`

形参：`player` 玩家

取消：不支持

描述：当玩家因为某些原因没有成功入睡时触发该事件
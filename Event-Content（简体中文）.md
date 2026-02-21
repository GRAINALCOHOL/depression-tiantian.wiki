# 使用事件系统实现你的功能

| [English](url) | > 简体中文 < |

## 情绪相关事件

### 📑进入战斗状态事件

实例：`EmotionEvent.ENTER_COMBAT_STATE_EVENT`

形参：`ServerPlayerEntity` 进入战斗状态的玩家

取消：不支持

描述：当玩家进入战斗状态时触发该事件

### 📑退出战斗状态事件

实例：`EmotionEvent.EXIT_COMBAT_STATE_EVENT`

形参：`ServerPlayerEntity` 退出战斗状态的玩家

取消：不支持

描述：当玩家退出战斗状态时触发该事件

### 📑进入禅定状态事件

实例：`EmotionEvent.ENTER_ZEN_STATE_EVENT`

形参：`ServerPlayerEntity` 进入禅定状态的玩家

取消：不支持

描述：当玩家进入禅定状态时触发

### 📑退出禅定状态事件

实例：`EmotionEvent.EXIT_ZEN_STATE_EVENT`

形参：`ServerPlayerEntity` 退出禅定状态的玩家

取消：不支持

描述：当玩家退出禅定模式时触发

### 📑禅定状态添加事件

实例：`EmotionEvent.ZEN_STATE_ADDITION_EVENT`

形参：
- `ServerBossBar` 添加的BossBar
- `ServerPlayerEntity` 被添加BossBar通知的玩家

取消：支持

描述：当玩家进入了一个BossBar通知范围时触发该事件

### 📑禅定状态移除事件

实例：`EmotionEvent.ZEN_STATE_REMOVAL_EVENT`

形参：
- `ServerBossBar` 移除的BossBar
- `ServerPlayerEntity` 被移除BossBar通知的玩家

取消：支持

描述：当玩家离开了一个BossBar通知范围时触发该事件
# Using the Event System to Implement Your Features

| > English < | [简体中文](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Event-Content%EF%BC%88%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%EF%BC%89) |

## Emotion Related Events

### 📑 Enter Combat State Event

Instance: `EmotionEvent.ENTER_COMBAT_STATE_EVENT`

Parameters: `ServerPlayerEntity` - The player entering combat state

Cancelable: No

Description: Triggered when a player enters combat state

### 📑 Exit Combat State Event

Instance: `EmotionEvent.EXIT_COMBAT_STATE_EVENT`

Parameters: `ServerPlayerEntity` - The player exiting combat state

Cancelable: No

Description: Triggered when a player exits combat state

### 📑 Enter Zen State Event

Instance: `EmotionEvent.ENTER_ZEN_STATE_EVENT`

Parameters: `ServerPlayerEntity` - The player entering zen state

Cancelable: No

Description: Triggered when a player enters zen state

### 📑 Exit Zen State Event

Instance: `EmotionEvent.EXIT_ZEN_STATE_EVENT`

Parameters: `ServerPlayerEntity` - The player exiting zen state

Cancelable: No

Description: Triggered when a player exits zen mode

### 📑 Zen State Addition Event

Instance: `EmotionEvent.ZEN_STATE_ADDITION_EVENT`

Parameters:
- `ServerBossBar` - The added BossBar
- `ServerPlayerEntity` - The player being notified of the BossBar addition

Cancelable: Yes

Description: Triggered when a player enters a BossBar notification range

### 📑 Zen State Removal Event

Instance: `EmotionEvent.ZEN_STATE_REMOVAL_EVENT`

Parameters:
- `ServerBossBar` - The removed BossBar
- `ServerPlayerEntity` - The player being removed from BossBar notification

Cancelable: Yes

Description: Triggered when a player leaves a BossBar notification range
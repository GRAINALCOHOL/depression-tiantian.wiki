# 语言：| [English](url) | > 简体中文 < |

配置文件位于`游戏目录/config/dtt/`目录下

## nearby_block_interval_ticks

父级：mental_heal_config

类型：整数

默认值：600

描述：附近方块提供情绪值恢复的间隔时间，单位为tick

## nearby_block_mode

父级：mental_heal_config

类型：字符串

可选值：
- everyone：应用附近所有方块的总恢复量
- max_only：仅应用恢复量最大的那一个
- nothing：不恢复

默认值：max_only

描述：决定附近哪些方块能提供情绪值恢复

## nearby_pet_interval_ticks

父级：mental_heal_config

类型：整数

默认值：600

描述：宠物恢复情绪值的间隔时间，单位为tick

## nearby_pet_mode

父级：mental_heal_config

类型：字符串

可选值：
- everyone：应用附近所有宠物的总恢复量
- exist：只要附近存在宠物就提供固定的恢复
- nothing：不恢复

默认值：exist

描述：决定附近哪些宠物能提供情绪值恢复

## nearby_jukebox_interval_ticks

父级：mental_heal_config

类型：整数

默认值：600

描述：唱片机恢复情绪值的间隔时间，单位为tick

## nearby_jukebox_mode

父级：mental_heal_config

类型：字符串

可选值：
- everyone：应用附近所有唱片机的总恢复量
- exist：只要附近存在唱片机就提供固定的恢复
- nothing：不恢复

默认值：exist

描述：决定附近哪些唱片机能提供情绪值恢复

## enable_price_floating

父级：villager_config

类型：布尔值

默认值：false

描述：启用后心理医生的商品价格会随供需关系浮动

## lowest_level_of_mental_health_scale

父级：villager_config

类型：整数

默认值：1

描述：村民售卖精神健康量表的所需等级

## base_price_of_mental_health_scale

父级：villager_config

类型：整数

默认值：6

描述：精神健康量表的基础价格

## max_uses_of_mental_health_scale

父级：villager_config

类型：整数

默认值：8

描述：精神健康量表的最大库存量

## lowest_level_of_mild_depression_tablet

父级：villager_config

类型：整数

默认值：1

描述：村民售卖轻度抗抑郁药片的所需等级

## base_price_of_mild_depression_tablet

父级：villager_config

类型：整数

默认值：20

描述：轻度抗抑郁药片的基础价格

## max_uses_of_mild_depression_tablet

父级：villager_config

类型：整数

默认值：10

描述：轻度抗抑郁药片的最大库存量

## lowest_level_of_insomnia_tablet

父级：villager_config

类型：整数

默认值：2

描述：村民售卖安眠药片的所需等级

## base_price_of_insomnia_tablet

父级：villager_config

类型：整数

默认值：30

描述：安眠药片的基础价格

## max_uses_of_insomnia_tablet

父级：villager_config

类型：整数

默认值：10

描述：安眠药片的最大库存量

## lowest_level_of_moderate_depression_tablet

父级：villager_config

类型：整数

默认值：2

描述：村民售卖中度抗抑郁药片的所需等级

## base_price_of_moderate_depression_tablet

父级：villager_config

类型：整数

默认值：30

描述：中度抗抑郁药片的基础价格

## max_uses_of_moderate_depression_tablet

父级：villager_config

类型：整数

默认值：10

描述：中度抗抑郁药片的最大库存量

## lowest_level_of_mdd_capsule

父级：villager_config

类型：整数

默认值：3

描述：村民售卖重度抗抑郁胶囊的所需等级

## base_price_of_mdd_capsule

父级：villager_config

类型：整数

默认值：40

描述：重度抗抑郁胶囊的基础价格

## max_uses_of_mdd_capsule

父级：villager_config

类型：整数

默认值：10

描述：重度抗抑郁胶囊的最大库存量

## lowest_level_of_mania_tablet

父级：villager_config

类型：整数

默认值：3

描述：村民售卖抗躁狂药片的所需等级

## base_price_of_mania_tablet

父级：villager_config

类型：整数

默认值：40

描述：抗躁狂药片的基础价格

## max_uses_of_mania_tablet

父级：villager_config

类型：整数

默认值：10

描述：抗躁狂药片的最大库存量

## enhanced_diary_generator

父级：diary_config

类型：布尔值

默认值：true

描述：启用后使用增强的日记生成器

## diary_translation_key_variant_count

父级：diary_config

类型：整数

默认值：3

描述：日记本地化时查找的变体数量

## gentle_mode

父级：diary_config

类型：布尔值

默认值：false

描述：启用后日记内容**可能**会变得更积极

## ema_factor

父级：diary_config

类型：浮点数

默认值：0.5

描述：通过话题总结感受关键词时，用于计算权重时的指数移动平均（EMA）因子，范围0.0到1.0，越接近1.0表示对最新数据的重视程度越高

## disable_mental_health_scale_cooldown

父级：item_config

类型：布尔值

默认值：false

描述：启用后使用精神健康量表将不再有冷却时间

## enhanced_mental_health_scale_action

父级：item_config

类型：布尔值

默认值：true

描述：是否启用增强的精神健康量表回复文案

## disposable_mental_health_scale

父级：item_config

类型：布尔值

默认值：true

描述：启用后精神健康量表在使用后会被消耗

## safer_combat

父级：combat_config

类型：布尔值

默认值：false

描述：启用后战斗状态下不会因为病情或困意闭眼/打盹

## easier_combat_state

父级：combat_config

类型：布尔值

默认值：false

描述：启用后无论情绪值如何，攻击或受击都将进入战斗状态

## disable_mental_trait_select_screen

父级：common_config

类型：布尔值

默认值：false

描述：启用后禁用精神特质选择界面

## mental_fatigue_trigger_chance_fixer

父级：common_config

类型：布尔值

默认值：true

描述：启用后使健康和躁狂状态的玩家不会触发精神疲劳，并使抗抑郁状态效果提供的额外触发概率翻倍

## max_distance_to_trigger_ptsd_by_sight

父级：common_config

类型：整数

默认值：20

描述：当玩家可能通过看到某个实体触发PTSD时，如果玩家与该实体之间的距离超过这个值，则不会触发PTSD

## boredom_strength

父级：common_config

类型：浮点数

默认值：1.6

描述：无聊值对情绪值恢复的影响强度，值越大，递减的速度越快

## universal_ptsd_black_list

父级：common_config

类型：字符串数组

默认值：["genericKill"]

描述：阻止某些伤害类型、实体或声音事件映射触发PTSD的黑名单

使用方法：

- 如果你想阻止某些伤害类型触发PTSD，就把你需要的伤害类型的id的“不带命名空间前缀，使用首字母小写驼峰命名法”版本添加进去，而且大概率只能使用原版的伤害类型
  - 比如：minecraft:generic_kill 应该写成 genericKill
- 如果你想阻止某些实体触发PTSD，就把它们完整的实体id添加进去
  - 比如：minecraft:zombie，这里不需要改
- 如果你想阻止某些声音事件映射触发PTSD，就把它们的映射目标添加进去
  - 声音事件映射定义位于`游戏目录/config/depression/damagesource-sound-map.toml`
- 与“player”相关的伤害类型和实体id是永远无法被阻止的

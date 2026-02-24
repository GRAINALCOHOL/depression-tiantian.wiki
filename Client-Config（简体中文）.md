# 语言：| [English](url) | > 简体中文 < |

配置文件位于`游戏目录/config/dtt/`目录下

## close_eyes_message_variant_count

父级：message_variant_config

类型：整数

默认值：3

描述：触发闭眼事件时发送的提示消息的变体数量

## mental_fatigue_message_variant_count

父级：message_variant_config

类型：整数

默认值：3

描述：触发精神疲劳事件时发送的提示消息的变体数量

## enhanced_kill_entity_message

父级：message_display_config

类型：布尔值

默认值：true

描述：是否启用增强的击杀实体提示消息，根据不同情绪值显示不同的文案

## heal_message_interval_ticks

父级：message_display_config

类型：整数

默认值：4800

描述：客户端每隔多少tick显示一次情绪恢复提示，单位为tick。设置1200以下会被视为1200。

## enhanced_ptsd_form_message

父级：message_display_config

类型：布尔值

默认值：true

描述：是否启用增强的PTSD形成提示消息

## enhanced_ptsd_disperse_message

父级：message_display_config

类型：布尔值

默认值：true

描述：是否启用增强的PTSD消散提示消息

## enhanced_ptsd_remission_message

父级：message_display_config

类型：布尔值

默认值：true

描述：是否启用增强的PTSD缓解提示消息

## close_eye_delay_ticks

父级：visual_config

类型：整数

默认值：60

描述：触发闭眼效果后，客户端延迟多少tick开始展示视觉效果

## disable_panting_visual_animation

父级：visual_config

类型：布尔值

默认值：false

描述：是否禁用触发PTSD喘息时的屏幕摇晃效果

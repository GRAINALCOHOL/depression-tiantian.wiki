# Language: | > English < | [简体中文](url) |

Configuration files are located in the `game directory/config/dtt/` folder.

## close_eyes_message_variant_count

Parent: message_variant_config

Type: Integer

Default: 3

Description: The number of message variants sent when the close-eye event is triggered.

## mental_fatigue_message_variant_count

Parent: message_variant_config

Type: Integer

Default: 3

Description: The number of message variants sent when the mental fatigue event is triggered.

## enhanced_kill_entity_message

Parent: message_display_config

Type: Boolean

Default: true

Description: Whether to enable enhanced kill entity messages, displaying different texts based on emotional values.

## heal_message_interval_ticks

Parent: message_display_config

Type: Integer

Default: 4800

Description: The interval (in ticks) at which the client displays emotional recovery messages. Values below 1200 will be treated as 1200 to avoid excessive frequency.

## enhanced_ptsd_formation_message

Parent: message_display_config

Type: Boolean

Default: true

Description: Whether to enable enhanced PTSD formation messages.

## enhanced_ptsd_dispersal_message

Parent: message_display_config

Type: Boolean

Default: true

Description: Whether to enable enhanced PTSD dispersal messages.

## enhanced_ptsd_remission_message

Parent: message_display_config

Type: Boolean

Default: true

Description: Whether to enable enhanced PTSD remission messages.

## close_eye_delay_ticks

Parent: visual_config

Type: Integer

Default: 60

Description: The delay (in ticks) before the client starts displaying visual effects after the close-eye effect is triggered.

## disable_panting_visual_animation

Parent: visual_config

Type: Boolean

Default: false

Description: Whether to disable the screen shake effect when PTSD panting is triggered.

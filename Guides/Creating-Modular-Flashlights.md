# Create a modular flashlight

A custom modular flashlight has two pieces:

1. A normal Anomaly LTX item section that describes the inventory item, visible scripted model, beam, and battery.
2. A Lua weapon-profile registration that allows its section, usually through a reusable attachment group.

The item is not usable by UTLF until its section is allowed by at least one modular profile and its mount class matches a weapon mount.

## 1. Create the item section

Use your normal item-config integration to add an addon section. This example includes the UTLF fields and a sensible battery-powered item setup:

~~~ini
[my_pack_compact_light]:addon
visual = dynamics\weapons\world\my_pack_compact_light_world.ogf
inv_name = st_my_pack_compact_light
inv_name_short = st_my_pack_compact_light
description = st_my_pack_compact_light_descr
inv_weight = 0.12
cost = 4500
icons_texture = ui\my_pack_icons
inv_grid_width = 1
inv_grid_height = 1
inv_grid_x = 0
inv_grid_y = 0

; Keep charge on each loose flashlight item.
use_condition = true
condition_bar = power_progess_bar
allow_repair = false
dont_stack = true

; Required UTLF identification and visible attachment model.
utlf_light_attachment = true
scripted_model = dynamics\weapons\wpn_lights_rifle\my_pack_compact_light
mount_class = rifle_side

; Model-specific transform below a compatible weapon mount.
adapter_position = 0,0,0
adapter_rotation = 0,0,0
adapter_scale = 1
adapter_bone = 0

; Emitter inside scripted_model.
light_bone = light
light_direction = 0,180,0
light_range = 45
light_cone_deg = 35
light_texture = my_pack\lights\spot_throw
light_color = 0.92,0.97,1.00,0.60
light_type = 2
light_shadow = true
light_hud_mode = false

; Optional but recommended explicit battery behaviour.
battery_type = batteries_dead
battery_consumption = 0.007
battery_flicker_threshold = 0.10

; Optional icon overlay when rax_icon_layers is installed.
attachment_icon_layer = ui\my_pack_compact_light_layer
~~~

The spelling power_progess_bar matches Anomaly's existing device-style power-bar convention.

## 2. Check the item/model contract

| Field | Required? | What to verify |
|---|---|---|
| utlf_light_attachment = true | Yes | It is the marker that lets UTLF recognize the item as a flashlight attachment. |
| scripted_model | Yes | This is the visible HUD attachment model. Use a path without .ogf. |
| mount_class | Yes | It must exactly match a weapon mount class, normally rifle_side or pistol_underbarrel. |
| adapter_position, adapter_rotation, adapter_scale, adapter_bone | Strongly recommended | These define how this particular model sits below a weapon mount. Defaults exist, but explicit values make the item predictable. |
| light_bone | Yes in practice | The named bone must exist in scripted_model; it is the beam origin. |
| light_range, light_cone_deg, light_texture, light_color | Strongly recommended | These are the item's own beam settings. |
| use_condition, condition_bar, allow_repair, dont_stack | Recommended | Keeps charge on each loose flashlight rather than allowing items with different charge to stack. |
| battery_type, battery_consumption | Optional | When omitted, UTLF uses the Framework MCM fallback values. |
| attachment_icon_layer | Optional | It only supplies the inventory overlay used with the optional icon-layer integration. |

The loose inventory/world visual and scripted_model serve different jobs. visual is the item the player sees in inventory and the world; scripted_model is the model UTLF attaches below the weapon mount.

## 3. Match the physical mount type

| If the item should fit… | Set mount_class to | Usually pair it with |
|---|---|---|
| A rifle/long-gun side or rail mount | rifle_side | A weapon profile using utlf_rifles |
| A handgun rail under the barrel | pistol_underbarrel | A weapon profile using utlf_pistols |

One item section has one mount_class. If the same artwork needs to fit both classes, create two item sections with the appropriate class and adapter values.

## 4. Register a reusable attachment group

The released framework registers groups from Lua. Create a uniquely named group rather than replacing a bundled group:

~~~lua
local GROUP_NAME = "my_pack_rifle_lights"

local GROUP_ITEMS = {
    "utlf_tactical_light",
    "utlf_tactical_light_m300c",
    "my_pack_compact_light",
}

function on_game_start()
    if utlf and utlf.register_attachment_group then
        utlf.register_attachment_group(GROUP_NAME, GROUP_ITEMS)
    else
        printf("[my_pack_lights] compatible UTLF framework script not available")
    end
end
~~~

Then opt a weapon profile into that group:

~~~lua
{
    sections = { "wpn_my_rifle" },
    mode = "modular",
    attachment_groups = { "my_pack_rifle_lights" },
    mount = {
        class = "rifle_side",
        position = { 0, 0, 0 },
        rotation = { 0, 0, 0 },
        scale = 1,
        bone = 0,
    },
}
~~~

register_attachment_group replaces the complete list for its named group. Do not register a one-item replacement under utlf_rifles, utlf_pistols, or base unless the table intentionally includes every item that group should contain. A unique group avoids removing the bundled lights from another patch.

The LTX section named **utlf_tactical_light_groups** does not register a custom group in the released framework; it is not a substitute for the Lua call above.

## 5. Put placement fixes in the right place

- Use adapter_* fields on the item when that model needs the same correction on every compatible weapon.
- Use mount.adapters[item_section] on a weapon profile when the correction applies only to that model on one weapon.
- Use mount.position and mount.rotation when every allowed flashlight is misplaced on one weapon.

The optional [UTLF Position Editor](../Tools/UTLF-Position-Editor) can export both the Lua mount shape and the item adapter values after visual tuning.

## 6. Test the finished item

1. Spawn the custom item and confirm its inventory/world model, name, icon, and description.
2. Drag it onto a weapon that lists its group or section.
3. Confirm the mount_class matches; a mismatch should not produce a usable attachment.
4. Draw the weapon, toggle the light, and test the visible model, light_bone, beam direction, and battery.
5. Detach or replace it and confirm that its charge is preserved.

See [Battery, beam, and MCM settings](../Reference/Battery-Beam-and-MCM) for beam rendering and battery fields.

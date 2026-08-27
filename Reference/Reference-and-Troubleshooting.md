# Reference and troubleshooting

This reference is for the released Lua-registration API. A weapon profile is a Lua table passed to utlf.register_pack or utlf.register_light; it is not a static weapon-LTX profile.

## Public API

| Function | Use it for |
|---|---|
| utlf.register_pack(pack_name, profiles) | Register an array of built-in and/or modular weapon profiles at game start. |
| utlf.register_light(section, profile) | Register one weapon section directly. Most patches should use register_pack instead. |
| utlf.register_attachment_group(group_name, sections) | Define or replace a reusable modular item group. |
| utlf.setup_builtin_light_pack(pack_name, profile, config) | Register one built-in profile with Framework-hosted MCM number settings and active-light rebuilding. |
| utlf.get_mcm_number(path, fallback, min, max) | Read and clamp an optional MCM numeric setting. |
| utlf.clamp_number(value, fallback, min, max) | Safely clamp a number from another configuration source. |
| utlf.rebuild_active_light(reason) | Recreate the enabled light on the active supported weapon after changing its profile. |
| utlf.get_default_toggle_key() / utlf.get_default_toggle_modifier() | Read the default control for an integration UI. |

The internal utlf_* modules are implementation details. Compatibility patches should call the public utlf facade only.

## Common profile fields

| Field | Type | Notes |
|---|---|---|
| sections | Lua array, or one string | Exact weapon section names covered by the profile. |
| mode | built_in or modular | Defaults to built_in. Choose one mode per profile. |
| reattach_delay_ms | Number | Delay used for known weapon-object replacements; defaults to 250. |
| replacement_window_ms | Number | Replacement grace window; defaults to 1000. |
| battery_type | String | Accepted battery inventory section. Falls back to Framework MCM when omitted. |
| battery_consumption | Number | Device-consumption value. The legacy alias battery_consumption_rate is also accepted. |
| battery_flicker_threshold | Number | Charge threshold for low-battery flicker; defaults to 0.10. |

When a later patch registers the same section, its profile replaces the earlier profile. A directly registered parent_section can provide a fallback to a child section, but explicit registration is safer for a variant with different HUD geometry.

## Built-in profile fields

| Field | Default | Purpose |
|---|---|---|
| fire_bone | HUD fire_bone, then wpn_body | HUD bone used to parent the hidden carrier. |
| fire_point | "0,0,0.035" | Local carrier offset. Supply this as a comma-separated string. |
| model | Weapon visual | Carrier model, without the .ogf extension. |
| attachment_scale | 0.001 | Keeps the carrier invisible. |
| light_bone | wpn_body | Emitter bone inside the carrier model. |
| light_direction | { 0, 0, 0 } | Beam direction in degrees. |
| range / cone_deg | 26 / 24 | Beam range and spot angle in degrees. |
| color / texture | Warm white / internal tactical torch | Beam appearance. |
| light_type | 2 | Engine spot-light type. |
| shadow / hud_mode | true / false | Renderer options. |
| volumetric and related fields | Disabled | Optional volumetric beam controls. |

Example:

~~~lua
{
    sections = { "wpn_my_fixed_light" },
    mode = "built_in",
    fire_point = "0,0,0.035",
    light_bone = "wpn_body",
    range = 36,
    cone_deg = 24,
}
~~~

For a walkthrough, see [Built-in flashlights](../Guides/Built-in-Flashlights).

## Modular weapon fields

| Field | Purpose |
|---|---|
| attachment_groups | Named groups of allowed flashlight item sections. New patches should use utlf_rifles or utlf_pistols, or a unique custom group. |
| allowed_attachments | Extra item sections allowed only on this profile. It combines with attachment_groups. |
| mount | One mount table for the normal case. |
| mounts | An array of mount tables for a weapon that accepts more than one mount class. |

Each mount supports these fields:

| Mount field | Default | Purpose |
|---|---|---|
| id | default | Stable identifier when using mounts. |
| class | rifle_side | Must match the attached item's mount_class. |
| position / rotation | { 0, 0, 0 } | Weapon-local transform. Rotations use degrees. |
| scale | 1 | Hidden root-mount scale. |
| bone | 0 | Parent bone on the weapon. |
| light_direction | None | Beam-direction correction shared by items on this mount. |
| adapters | None | Item-section keyed model corrections and optional direction overrides. |

The adapter table supports position, rotation, scale, bone, and light_direction. An adapters.default entry supplies the fallback override for every item on that mount.

Example:

~~~lua
{
    sections = { "wpn_my_modular_rifle" },
    mode = "modular",
    attachment_groups = { "utlf_rifles" },
    allowed_attachments = { "my_pack_special_light" },
    mount = {
        class = "rifle_side",
        position = { -0.03, 0.02, 0.25 },
        rotation = { 0, 180, -90 },
        scale = 1,
        bone = 0,
        light_direction = { 0, 180, 0 },
        adapters = {
            ["my_pack_special_light"] = {
                position = { 0, -0.005, 0 },
            },
        },
    },
}
~~~

For a workflow and class chart, see [Modular weapon support](../Guides/Modular-Weapon-Support).

## Modular flashlight item fields

| LTX field | Purpose |
|---|---|
| utlf_light_attachment = true | Identifies the item as a UTLF modular attachment. |
| scripted_model | Visible model nested under the weapon mount. |
| mount_class | Must match a selected weapon mount. |
| adapter_position, adapter_rotation, adapter_scale, adapter_bone | Item-model transform below the mount. |
| light_bone, light_direction | Emitter bone and item fallback beam direction. |
| light_range, light_cone_deg, light_texture, light_color | Beam settings. |
| light_type, light_shadow, light_hud_mode, light_volumetric* | Renderer settings. |
| battery_type, battery_consumption, battery_flicker_threshold | Battery behaviour. |
| use_condition, condition_bar, allow_repair, dont_stack | Recommended loose-item charge behaviour. |
| attachment_icon_layer | Optional inventory icon overlay. |

See [Create a modular flashlight](../Guides/Creating-Modular-Flashlights) for a full item template.

## Load order and runtime behaviour

- Load UTLF before every compatibility patch that calls its API.
- Load a weapon mod before the UTLF patch that names that weapon's sections.
- Do not install two patches that register the same section unless the later profile is intentionally meant to win.
- The light can restore after save/load when the same registered weapon is drawn.
- Normal weapon switches turn the active tactical light off. UTLF only carries state through its known 3DSS magnifier replacement path.
- Showing a non-weapon HUD item temporarily suspends the active emitter and pauses drain; returning to the same weapon resumes it.
- Drag/drop is the primary modular attach path. rax_icon_layers adds the optional inventory overlay; custom_functor_autoinject adds detach and unload-battery context actions when present.

## Troubleshooting

| Symptom | Check |
|---|---|
| The toggle does nothing | Confirm the active weapon's exact section is registered, UTLF loads before the patch, and the log contains the registration line. |
| A built-in beam is misplaced | Start with fire_bone and fire_point, then verify that light_bone exists in the chosen carrier model. |
| A modular flashlight will not attach | Confirm utlf_light_attachment = true, that the section is allowed by the profile, and that item mount_class equals a weapon mount class. |
| The item attaches but no model or beam appears | Check scripted_model, light_bone, and the item's adapter fields; then redraw the weapon. |
| One flashlight model is wrong but others are correct | Add a mount.adapters[item_section] override. Do not move the shared mount. |
| Every flashlight is offset on one weapon | Correct that weapon's mount position, rotation, scale, or bone. |
| The beam points the wrong way | Set mount.light_direction for a shared modular correction, an item-specific adapter direction for one item, or light_direction on the item for its general fallback. |
| The light immediately turns off | Insert the configured battery, test with batteries disabled in MCM, or lower battery_consumption. Lights switch off at 5% charge. |
| A custom light ignores the stock Modular Flashlights MCM page | Expected. That page controls only the six bundled UTLF item sections. |
| Bundled lights disappeared from a weapon patch | Check that a custom register_attachment_group call did not replace utlf_rifles, utlf_pistols, or base with an incomplete list. |

Search the game log for **[utlf]**. The framework reports registrations, mount-class mismatches, attachment failures, battery failures, and light lifecycle events there.

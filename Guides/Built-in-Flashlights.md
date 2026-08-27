# Built-in flashlights

Use a built-in profile when the weapon already has a fixed light, or when it should have a scripted beam but must not accept a detachable UTLF flashlight item.

UTLF creates a hidden carrier attachment and places the light emitter on that carrier. It does not create a visible inventory item, a modular mount, or an attachment allow-list.

## Start with a working profile

Register a simple profile first. The defaults are intentionally enough for many weapons.

~~~lua
local PACK_NAME = "My Integrated Lights"

local PROFILES = {
    {
        sections = { "wpn_my_integrated_rifle" },
        mode = "built_in",

        range = 36,
        cone_deg = 24,
        texture = "utlf\\lights\\spot_throw",
        color = { 1.00, 0.95, 0.88, 0.55 },
    },
}

function on_game_start()
    if utlf and utlf.register_pack then
        utlf.register_pack(PACK_NAME, PROFILES)
    end
end
~~~

Draw the weapon and toggle UTLF before adding placement overrides. A beam that works in the wrong place is much easier to diagnose than a profile with several untested changes.

## Tune placement only when needed

Add the following fields to the profile when the beam begins at the wrong place or points the wrong way:

~~~lua
{
    sections = { "wpn_my_integrated_rifle" },
    mode = "built_in",

    -- Hidden carrier: parent it to this HUD bone and offset it locally.
    fire_bone = "wpn_body",
    fire_point = "0.000,0.015,0.080",

    -- The carrier defaults to the weapon visual. Supply a model only when
    -- the default model is unsuitable. Omit the .ogf extension.
    model = "dynamics\\weapons\\wpn_my_integrated_rifle",
    attachment_scale = 0.001,

    -- Emitter inside the carrier model.
    light_bone = "wpn_body",
    light_direction = { 0, 0, 0 },
}
~~~

| Field | Set it to | Why it matters |
|---|---|---|
| fire_bone | A bone on the weapon HUD | This is where UTLF parents its hidden carrier. If omitted, UTLF uses the HUD fire_bone and then wpn_body. |
| fire_point | An x,y,z **string**, such as "0,0,0.035" | Local offset of the carrier below fire_bone. Change this to move the whole beam origin. |
| model | A carrier model path without .ogf | Defaults to the weapon visual. The selected model must contain light_bone. |
| attachment_scale | Usually 0.001 | Keeps the carrier invisible. It is not a placement control. |
| light_bone | A bone inside the carrier model | UTLF attaches the scripted emitter to this bone. |
| light_direction | An x,y,z Lua table in degrees | Rotates the beam after its emitter bone has been selected. |

Use fire_point to correct the location and light_direction to correct the aim. Do not change the carrier scale to compensate for a bad offset.

## Tune the beam

These fields belong directly on the built-in Lua profile:

~~~lua
range = 48,
cone_deg = 32,
texture = "utlf\\lights\\spot_balanced",
color = { 0.92, 0.97, 1.00, 0.60 },
light_type = 2,
shadow = true,
hud_mode = false,
volumetric = false,

battery_type = "batteries_dead",
battery_consumption = 0.006,
battery_flicker_threshold = 0.10,
~~~

Rotation and cone values are in degrees. The framework converts them for the game engine. See [Battery, beam, and MCM settings](../Reference/Battery-Beam-and-MCM) for a field-by-field explanation and the MCM-backed version of a built-in profile.

## Variants and replacement sections

Register one shared profile only if every section has identical placement:

~~~lua
{
    sections = { "wpn_my_rifle", "wpn_my_rifle_alt" },
    mode = "built_in",
    range = 36,
    cone_deg = 24,
}
~~~

If an optic, stock, handguard, or replacement section changes the HUD model, use a second profile with that section and its own placement values. This avoids a correct beam on one variant becoming an offset beam on another.

## Built-in checklist

1. The exact weapon section is registered and appears in the **[utlf]** log.
2. The profile uses mode = "built_in"; it has no mount or attachment group.
3. The carrier model exists and contains the chosen light_bone.
4. fire_bone exists on the HUD model and fire_point is a comma-separated string.
5. The light is tested while drawing, aiming, reloading, sprinting, and using every supported variant.

Use [Modular weapon support](Modular-Weapon-Support) instead if the player should be able to install, remove, recharge, or swap a flashlight item.

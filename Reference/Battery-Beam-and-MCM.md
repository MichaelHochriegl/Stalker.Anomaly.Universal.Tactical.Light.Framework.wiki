# Battery, beam, and MCM settings

Built-in profiles store their light settings in Lua. Modular flashlight items store their own settings in LTX. The field names differ, but they describe the same beam.

## Beam fields by flashlight type

| Meaning | Built-in Lua profile | Modular flashlight LTX item |
|---|---|---|
| Range | range | light_range |
| Cone angle in degrees | cone_deg | light_cone_deg |
| Texture | texture | light_texture |
| RGBA colour | color = { r, g, b, a } | light_color = r,g,b,a |
| Renderer type | light_type | light_type |
| Dynamic shadows | shadow | light_shadow |
| HUD lighting path | hud_mode | light_hud_mode |
| Volumetric enabled | volumetric | light_volumetric |
| Volumetric distance/intensity/quality | volumetric_distance, volumetric_intensity, volumetric_quality | light_volumetric_distance, light_volumetric_intensity, light_volumetric_quality |

UTLF uses spot light type 2 by default. Cone angle, light_direction, mount rotation, and adapter rotation use degrees in configuration.

### Built-in example

~~~lua
{
    sections = { "wpn_my_rifle" },
    mode = "built_in",

    range = 52,
    cone_deg = 22,
    texture = "utlf\\lights\\spot_throw",
    color = { 0.90, 0.96, 1.00, 0.60 },
    light_type = 2,
    shadow = true,
    hud_mode = false,

    volumetric = true,
    volumetric_distance = 0.25,
    volumetric_intensity = 0.02,
    volumetric_quality = 0.25,
}
~~~

### Modular item example

~~~ini
light_range = 52
light_cone_deg = 22
light_texture = utlf\lights\spot_throw
light_color = 0.90,0.96,1.00,0.60
light_type = 2
light_shadow = true
light_hud_mode = false

light_volumetric = true
light_volumetric_distance = 0.25
light_volumetric_intensity = 0.02
light_volumetric_quality = 0.25
~~~

UTLF ships three tactical-light beam textures:

| Texture | Good starting point for |
|---|---|
| utlf\lights\spot_throw | A focused long-range light |
| utlf\lights\spot_balanced | A general-purpose carbine light |
| utlf\lights\spot_flood | A wide, close-range pistol or utility light |

shadow = true and light_shadow = true are the defaults. hud_mode = false and light_hud_mode = false are the stable defaults for most shadowed weapon lights. Change either only after testing the exact profile in game.

## Batteries and charge

Add these fields to a built-in Lua profile:

~~~lua
battery_type = "batteries_dead",
battery_consumption = 0.006,
battery_flicker_threshold = 0.10,
~~~

Use their LTX counterparts on a modular flashlight item:

~~~ini
battery_type = batteries_dead
battery_consumption = 0.006
battery_flicker_threshold = 0.10
~~~

| Field | Behaviour |
|---|---|
| battery_type | Exact inventory section of the accepted battery item. |
| battery_consumption | Anomaly device-consumption value, not a percentage. Smaller values drain more slowly; 0 disables drain for that profile. |
| battery_flicker_threshold | Remaining charge where brief low-battery dropouts begin. The default is 0.10. Set 0.05 or lower to disable flicker. |

UTLF switches a battery-powered light off at 5% charge. The default fallback battery is batteries_dead with 0.008 consumption. A profile that omits battery_type or battery_consumption uses the Framework MCM fallback.

For loose modular lights, retain the standard per-item charge fields:

~~~ini
use_condition = true
condition_bar = power_progess_bar
allow_repair = false
dont_stack = true
~~~

While attached, a modular light's charge is stored on the weapon's UTLF state so weapon durability is untouched. Swapping or detaching restores the flashlight item with its current charge.

## What the built-in MCM pages control

The **Framework** MCM page controls the toggle, battery enablement, no-battery symbol, and fallback battery type/drain. Disabling batteries there stops drain and preserves the saved charge for later.

The **Modular Flashlights** MCM page controls range, cone, battery type, and drain for UTLF's six bundled flashlight sections only. A third-party modular item keeps the values from its own LTX section unless its author supplies a separate integration.

## Optional: add MCM sliders to a built-in patch

Use setup_builtin_light_pack when a built-in profile needs live MCM range/cone settings. Keep the page identifier unique to the patch.

~~~lua
local PACK_NAME = "My Configurable Lights"

local PROFILE = {
    sections = { "wpn_my_rifle", "wpn_my_rifle_alt" },
    mode = "built_in",
    battery_type = "batteries_dead",
    battery_consumption = 0.006,
}

local CONFIG = {
    page = "my_configurable_lights",
    rebuild_reason = "My configurable light settings changed",
    numbers = {
        range = { def = 32, min = 5, max = 80 },
        cone_deg = { def = 24, min = 8, max = 60 },
    },
}

function on_game_start()
    if utlf and utlf.setup_builtin_light_pack then
        utlf.setup_builtin_light_pack(PACK_NAME, PROFILE, CONFIG)
    end
end
~~~

Place the MCM callback in a separate, uniquely named script:

~~~lua
function on_mcm_load()
    return {
        id = "my_configurable_lights",
        sh = true,
        gr = {
            { id = "range", type = "track", val = 2, min = 5, max = 80, step = 1, def = 32 },
            { id = "cone_deg", type = "track", val = 2, min = 8, max = 60, step = 1, def = 24 },
        },
    }, "utlf"
end
~~~

UTLF re-registers that built-in profile and rebuilds an enabled active light when the player changes either option.

# Start here: create a weapon patch

UTLF discovers supported weapons when a compatibility patch registers Lua profiles at game start. Start with one weapon, make the default light work, then add placement and beam tuning.

## 1. Decide what the player can do

| Weapon behaviour | Profile mode | What the profile owns |
|---|---|---|
| The light is part of the weapon and cannot be swapped | **built_in** | The beam and its position on the weapon |
| The player should attach, remove, or swap an inventory flashlight | **modular** | The weapon-side mount only |

For a modular profile, the flashlight item—not the weapon profile—owns the visible model, beam, and battery settings.

## 2. Add one startup script

Create a uniquely named script in the patch's gamedata/scripts folder. The following is the smallest useful built-in test. Replace the example weapon section with the exact section that the player equips.

~~~lua
local PACK_NAME = "My Weapon Pack"

local PROFILES = {
    {
        sections = { "wpn_my_weapon" },
        mode = "built_in",
    },
}

function on_game_start()
    if utlf and utlf.register_pack then
        utlf.register_pack(PACK_NAME, PROFILES)
    else
        printf("[my_weapon_pack] compatible UTLF framework script not available")
    end
end
~~~

Use a filename that is unique to the patch, for example my_weapon_pack_utlf.script. UTLF must load before this patch in MO2.

The released framework registers weapon profiles from Lua. Use the startup script above rather than static weapon-profile fields.

## 3. Perform the first test

1. Load UTLF, the weapon mod, and then the compatibility patch.
2. Spawn or obtain the exact registered weapon section and draw it.
3. Press the UTLF toggle, **Alt + L** by default.
4. Search the game log for **[utlf] registered wpn_my_weapon from My Weapon Pack**.
5. If the light appears but is misplaced, keep the registration and tune the appropriate profile fields; do not start by adding more weapon sections.

The minimum built-in profile uses the framework defaults: the weapon visual as a hidden carrier, the HUD fire bone when available, a warm 26-range spot beam, and the Framework MCM battery fallback.

## 4. Add the real sections

Use one profile with multiple sections only when every listed section has the same HUD placement and beam behaviour:

~~~lua
{
    sections = {
        "wpn_my_rifle",
        "wpn_my_rifle_suppressed",
    },
    mode = "built_in",
}
~~~

Give a visually different optic, replacement, or alternate HUD model its own profile. UTLF can fall back to a registered parent_section, but an explicit profile is safer whenever the child uses a different HUD layout.

## 5. Continue on the matching path

- For a fixed integrated light, follow [Built-in flashlights](Built-in-Flashlights).
- For a removable flashlight item, follow [Modular weapon support](Modular-Weapon-Support).
- For a new flashlight model/item, follow [Create a modular flashlight](Creating-Modular-Flashlights).

Keep [Reference and troubleshooting](../Reference/Reference-and-Troubleshooting) open when a profile registers but does not behave as expected.

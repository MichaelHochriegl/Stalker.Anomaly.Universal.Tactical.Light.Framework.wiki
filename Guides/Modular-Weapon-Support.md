# Modular weapon support

Use a modular profile when a player should drag a flashlight item onto a weapon in inventory. The weapon profile defines the **mount**. The attached item defines the **visible flashlight model**, emitter, beam, and battery.

That split is the key to a reliable setup:

| Put this on the weapon Lua profile | Put this on the flashlight LTX item |
|---|---|
| Which items are allowed | Item marker and mount class |
| Mount class, position, rotation, scale, and bone | Visible model and model-specific adapter transform |
| Weapon-wide beam-direction correction | Emitter bone, beam, colour, battery, and item fallback direction |

## Minimum long-gun profile

The following complete startup script enables the two bundled rifle lights on one weapon. Its transform is only an example—every weapon needs its own tested placement.

~~~lua
local PACK_NAME = "My Modular Rifles"

local PROFILES = {
    {
        sections = { "wpn_my_rifle" },
        mode = "modular",
        attachment_groups = { "utlf_rifles" },

        mount = {
            class = "rifle_side",
            position = { -0.030, 0.020, 0.250 },
            rotation = { 0, 180, -90 },
            scale = 1,
            bone = 0,
            light_direction = { 0, 180, 0 },
        },
    },
}

function on_game_start()
    if utlf and utlf.register_pack then
        utlf.register_pack(PACK_NAME, PROFILES)
    end
end
~~~

The player must attach a compatible item in inventory before the weapon can produce a light. A modular weapon with no saved flashlight item correctly does nothing when toggled.

## Choose a matching group and mount class

| Weapon type | Bundled group | Item mount class | Use it for |
|---|---|---|---|
| Rifle, SMG, PDW, shotgun, or precision rifle | utlf_rifles | rifle_side | M600DF and M300C |
| Handgun | utlf_pistols | pistol_underbarrel | X300U-B, FOXTROT1X, BALDR Pro, and TLR-1 HL |

An item must satisfy both checks:

1. Its section must be in the profile's allowed attachments.
2. Its LTX mount_class must equal the selected weapon mount's class.

The class check is deliberate. A pistol light cannot attach to a rifle_side mount, even if it was accidentally included in the weapon's allow-list.

## Minimal handgun profile

Use the pistol group and pistol_underbarrel class for a conventional weapon-light rail:

~~~lua
{
    sections = { "wpn_my_pistol" },
    mode = "modular",
    attachment_groups = { "utlf_pistols" },

    mount = {
        class = "pistol_underbarrel",
        position = { 0, -0.006, 0.140 },
        rotation = { 180, 0, 0 },
        scale = 1,
        bone = 0,
        light_direction = { 0, 180, 0 },
    },
}
~~~

Again, treat the numbers as a starting shape only. Test the result with every flashlight that this profile permits.

## Correct one flashlight without moving every flashlight

The mount transform applies to every attached item. If only one model clips or floats, add an adapter override for that item under the mount:

~~~lua
mount = {
    class = "rifle_side",
    position = { -0.030, 0.020, 0.250 },
    rotation = { 0, 180, -90 },
    scale = 1,
    bone = 0,
    light_direction = { 0, 180, 0 },

    adapters = {
        ["utlf_tactical_light_m300c"] = {
            position = { 0, -0.007, 0.003 },
            rotation = { 0, 0, 0 },
            scale = 1,
            bone = 0,
        },
    },
}
~~~

Use an item adapter override for a correction unique to this weapon. Put a correction on the flashlight item's adapter_* fields only when it should apply on every weapon of that mount class.

For beam direction, UTLF resolves the most specific value first:

1. adapters[item_section].light_direction
2. adapters.default.light_direction
3. mount.light_direction
4. The flashlight item's light_direction

## Restrict or extend the compatible lights

attachment_groups and allowed_attachments are combined. Use a group for a reusable list, and allowed_attachments for a weapon-specific exception:

~~~lua
{
    sections = { "wpn_my_special_rifle" },
    mode = "modular",
    attachment_groups = { "my_pack_rifle_lights" },
    allowed_attachments = { "my_pack_special_light" },
    mount = {
        class = "rifle_side",
        position = { 0, 0, 0 },
        rotation = { 0, 0, 0 },
        scale = 1,
        bone = 0,
    },
}
~~~

Define a custom group from Lua as described in [Create a modular flashlight](Creating-Modular-Flashlights). The LTX section named **utlf_tactical_light_groups** does not register a custom group in the released framework.

## Advanced: one weapon with more than one mount class

Use mounts when a hybrid weapon genuinely needs different physical mount types. UTLF selects the first mount whose class matches the attached flashlight item.

~~~lua
{
    sections = { "wpn_my_hybrid" },
    mode = "modular",
    attachment_groups = { "utlf_rifles", "utlf_pistols" },

    mounts = {
        {
            id = "side_rail",
            class = "rifle_side",
            position = { -0.03, 0.02, 0.25 },
            rotation = { 0, 180, -90 },
            scale = 1,
            bone = 0,
        },
        {
            id = "trigger_guard",
            class = "pistol_underbarrel",
            position = { 0, -0.01, 0.14 },
            rotation = { 180, 0, 0 },
            scale = 1,
            bone = 0,
        },
    },
}
~~~

Use this only when the weapon really supports both kinds of item. A normal rifle should have one rifle_side mount.

## Test before shipping

1. Attach each allowed flashlight in inventory.
2. Verify that a wrong-class flashlight is rejected.
3. Draw the weapon and check the model, beam origin, and beam direction.
4. Test idle, aim, reload, sprint, inspect, and every registered variant.
5. Swap one attached light for another and confirm the old item returns with its retained charge.

The optional [UTLF Position Editor](../Tools/UTLF-Position-Editor) is the fastest way to tune a modular mount and an item adapter in game.

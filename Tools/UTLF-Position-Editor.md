# UTLF Position Editor

UTLF Position Editor is an in-game authoring tool for **modular** UTLF lights. It reads the active weapon's registered Lua profile and its attached flashlight item, lets you tune the weapon mount or that item's adapter, and exports the matching Lua or LTX values.

It is for patch authors, not normal gameplay. Load it while configuring a weapon or flashlight patch, then disable it before packaging the patch.

## What it can edit

| Editor target | Use it to tune | Put the final values in |
|---|---|---|
| Mount | The hidden root shared by all compatible lights on one weapon | The weapon's Lua mount or mounts profile fields |
| Adapter | The selected flashlight model below that root | The item's LTX adapter fields, or an item-specific adapters table inside that weapon's mount |

Start with **Mount**. Its transform affects every compatible light on that weapon. Use **Adapter** only when one flashlight model needs a correction that the others do not.

The editor supports modular profiles only. A built-in light has no modular mount or visible child model to tune; adjust its fire_point, light_bone, and light_direction in the built-in Lua profile instead.

## Requirements and load order

- Universal Tactical Light Framework.
- A loaded modular weapon patch for the active weapon.
- A compatible UTLF modular flashlight attached to that weapon in inventory.

Load in this order:

1. Universal Tactical Light Framework
2. The target weapon patch
3. UTLF_PositionEditor

The editor must load last so it can read the final profile registered by the target patch.

## Fast workflow

1. Attach a compatible modular flashlight to the weapon in inventory and draw it.
2. Press **F8** to open the editor.
3. Choose **Mount** for the shared weapon mount or **Adapter** for the selected flashlight model.
4. Adjust position, rotation, and scale. Turn on the UTLF light to preview LX, LY, and LZ beam direction live.
5. Use **Copy Snip** or **Save Snip**.
6. Paste only the appropriate exported block into the source patch.
7. Press **Refresh** after switching the active weapon or attached flashlight.
8. Reload without the editor and test the saved values.

The editor reapplies its current values against the live animated weapon pose. It does not force ADS, pause the game, or suppress idle animations.

## Understand the two export modes

### Mount export: a complete Lua weapon-profile entry

When **Mount** is selected, the export preserves the active profile's sections, mode, attachment groups, and allowed attachments. It then writes the edited mount data.

For a normal one-mount weapon, the output uses mount:

~~~lua
{
    sections = { "wpn_my_rifle" },
    mode = "modular",
    attachment_groups = { "utlf_rifles" },
    allowed_attachments = { "my_pack_special_light" },
    mount = {
        class = "rifle_side",
        position = { -0.030, 0.020, 0.250 },
        rotation = { 0, 180, -90 },
        scale = 1,
        bone = 0,
        light_direction = { 0, 180, 0 },
    },
},
~~~

If the active profile has more than one mount, the export retains all of them as a mounts table. Keep that table intact; UTLF selects the mount whose class matches the attached flashlight item.

Paste a mount export into the profile array passed to utlf.register_pack. It is a replacement profile entry, not a small LTX override.

### Adapter export: choose one of two alternatives

When **Adapter** is selected, the preview intentionally contains two separately labelled blocks:

| Choose | Put it in | Use it when |
|---|---|---|
| Option A | The flashlight item's existing LTX section | The correction should apply to this model on every compatible weapon. |
| Option B | The active weapon profile's mount.adapters table | The correction applies only to this model on this one weapon. |

Option A contains mount_class plus adapter_position, adapter_rotation, adapter_scale, and adapter_bone:

~~~ini
mount_class = rifle_side
adapter_position = 0,-0.007,0.003
adapter_rotation = 0,0,0
adapter_scale = 1
adapter_bone = 0
~~~

Option B is a Lua item-specific override:

~~~lua
adapters = {
    ["utlf_tactical_light_m300c"] = {
        position = { 0, -0.007, 0.003 },
        rotation = { 0, 0, 0 },
        scale = 1,
        bone = 0,
    },
}
~~~

Do **not** paste the complete mixed adapter preview into one file. Choose Option A or Option B according to the scope of the correction.

## Copy, save, and inspect

**Copy Snip** attempts to put the ready-to-paste output on the clipboard and always tries to write the latest preview to utlf_position_editor_latest.lua in the game-config folder.

**Save Snip** appends the same output to utlf_position_editor_exports.lua and refreshes the latest-preview file.

**Copy Val** and **Paste Val** keep a transform in the current editor session. Copy Val also attempts to copy a compact Lua expression through the ImGui clipboard binding when it is available.

With a valid modular weapon/light context, opening the editor starts its demo-camera inspection session. The camera follows the active transform bone, or wpn_body as a fallback, until it settles. Press **Tab** to return mouse control from the demo camera to the panel; use **Recenter** when the starting view is awkward.

If console camera commands are unavailable, the editor still allows UI editing and export. Only the inspection-camera control is unavailable.

## Controls

- **F8** opens the editor. **Tab** returns mouse control from the demo camera.
- **Esc** cancels an exact-value entry, or closes the editor when no value is being entered.
- **M** and **A** select Mount and Adapter. **R** recenters; **S** saves; **C** and **V** copy and paste values.
- **Refresh** reloads the active weapon/light context. **Reset** restores the original transform for that context; **Zero** applies a zero transform with scale 1.
- **1–6** enter exact x, y, z, rx, ry, rz values; **7** edits scale; **8**, **9**, and **0** edit LX, LY, and LZ; **Enter** applies the value.
- Arrow keys nudge x/y; **Page Up** and **Page Down** nudge z; **Insert** and **Delete** change scale; **Home** switches between position and rotation nudge modes.
- Numpad 1–9 and 0 provide the matching nudge and mode-switch aliases.

The sliders are the primary visual controls. Click a value cell to enter an exact number. Position, rotation, and beam-direction values are exported in the same degree-based format used by UTLF profiles.

## Common messages

| Message | What to do |
|---|---|
| Unsupported active item | Draw a weapon registered by the loaded UTLF patch. |
| Only modular profiles are supported | Use the built-in profile guide for this weapon instead. |
| Attach a UTLF modular light item first | Attach a compatible light in inventory, then redraw the weapon. |
| No compatible weapon mount is defined | Make the weapon mount class match the attached item's mount_class. |
| The selected light item has no adapter | Add the item's adapter fields, then Refresh. |
| Toggle UTLF light on for live beam preview | Enable the light before adjusting LX, LY, or LZ. |
| Demo camera disabled | UI editing/export still work; only camera control is unavailable. |
| Write failed | Check permissions for the two generated Position Editor Lua files. |

For profile setup, see [Modular weapon support](../Guides/Modular-Weapon-Support). For item-side adapter fields, see [Create a modular flashlight](../Guides/Creating-Modular-Flashlights).

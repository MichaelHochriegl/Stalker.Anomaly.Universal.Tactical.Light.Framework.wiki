# UTLF weapon-author guide

Weapon support is registered from a small Lua startup script through the public `utlf` API.

A custom modular flashlight still needs its normal LTX item section, but a weapon profile or attachment group must be registered in Lua.

## Pick the right flashlight type first

Each supported weapon profile uses one of these modes:

| If the weapon needs… | Use this mode | Start here |
|---|---|---|
| A fixed, integrated, or permanently fitted light | `built_in` | [Built-in flashlights](Guides/Built-in-Flashlights) |
| A player-removable inventory flashlight | `modular` | [Modular weapon support](Guides/Modular-Weapon-Support) |
| A new flashlight item/model for modular weapons | An LTX item plus Lua group registration | [Create a modular flashlight](Guides/Creating-Modular-Flashlights) |

**Built-in** means UTLF creates a beam on the weapon's existing model. It does not add an inventory item or a visible attachment model.

**Modular** means the weapon supplies a hidden mount, while the flashlight item supplies the visible model, its emitter, beam settings, and battery settings. The player drags a compatible flashlight onto the weapon in inventory.

## Recommended reading order

1. [Start here: create a weapon patch](Guides/Getting-Started)
2. Choose either [Built-in flashlights](Guides/Built-in-Flashlights) or [Modular weapon support](Guides/Modular-Weapon-Support)
3. Read [Battery, beam, and MCM settings](Reference/Battery-Beam-and-MCM) when tuning the light itself
4. Read [Create a modular flashlight](Guides/Creating-Modular-Flashlights) only when adding a new flashlight item
5. Use the optional [UTLF Position Editor](Tools/UTLF-Position-Editor) to tune a modular mount or adapter in game
6. Keep [Reference and troubleshooting](Reference/Reference-and-Troubleshooting) nearby while testing

## Rules that prevent most setup problems

- Load UTLF before the compatibility patch in MO2.
- Register only final weapon sections that you have tested. A later registration for the same section replaces an earlier one.
- Use a built-in profile for a fixed light and a modular profile for a detachable item; do not try to combine both on one profile.
- In a modular setup, the weapon owns the mount and the flashlight item owns the model and beam. Keep those responsibilities separate.
- Test every optic, stock, replacement, or variant section whose HUD placement can differ.

The default UTLF toggle is `Alt + L`; players can change it under **Universal Tactical Light Framework > Framework** in MCM.

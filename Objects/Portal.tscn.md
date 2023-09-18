![Replace With Gif](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/Objects/Portal.tscn.png)

Portal represents an alternative end to a level. When a player touches it, they don't complete the level,
but get sent to a different one. Optionaly they can unlock stuff.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Portal.tscn`
Script | Portal.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Teleporter
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Normal
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Selected

### Editable Properties

Property | Type
:---: | :---:
`scale` | Vector2
`rotation` | float
`z_index` | int
`color` | Color
`order` | int
`tele_destination` | String
`type` | int
`unlock` | String

### [[Edit Mode|Level-Editor#Edit]] Interactions

Portal has no edit mode interactions.

## Description

Portal is represented with a spiraling velvet circle.

## Usage

Portals main intended use is to unlock locked levels in level groups, but they can be used
outside of this narrow purpose.

If you are using portals as the unlock requirement, place it somewhere where it's difficult
to get to, difficult to find, or both. How to setup unlocks is more thoroughly explained [[here|Unlock Requirements]].

Portals can also go to levels that aren't selectable from the menu. You can have 20 levels in the
level group menu, and the many more hidden levels accessible with portals.

## Trivia

 - In plat, portal and finish were the same object. Now, they only share a script.
 - The portal sprite is original from Greenbox Adventures, an unreleased game that predated both SR and plat.

## Pictures

The sprite sheet of the portal animation.

![Portal Sprite Sheet](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/portal.png)

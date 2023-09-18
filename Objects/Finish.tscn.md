![Finish](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/Objects/Finish.tscn.png)

Finish represents the end point of the level. When a player touches it, they complete the level.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Finish.tscn`
Script | Portal.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Teleporter
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Finish
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Special

### Editable Properties

Property | Type
:---: | :---:
`scale` | Vector2
`rotation` | float
`z_index` | int
`color` | Color
`tele_destination` | String
`par` | float
`type` | int
`unlock` | String

### [[Edit Mode|Level-Editor#Edit]] Interactions

Finish has no edit mode interactions.

## Description

Finish can be either [[XT9|XT9]] or [[S1|S1]] calling for help. Which is chosen depends on what type it is set to,
and what character the player is playing as.

In the editor finish is represented with a head of the character that is chosen to appear as the damsel,
which is also outlined with a checkboard pattern like a finish flag.

## Usage

Finish should be placed, as you might guess, at the end of the level.

Finish is also used for a few other important things, it specifies:

 - the levels par time,
 - the level that you are sent to after you beat this level,
 - optionally what unlocks after you beat the level.

However, placing down a finish isn't required. You most likely should,
but you don't have to.

(How to setup unlocks is more thoroughly explained [[here|Unlock Requirements]])

## Trivia

## Pictures

Screenshot of XT9 as the finish in the editor.

![Screenshot of the finish with XT9 as damsel in the Godot editor](https://github.com/Tab-e-n/blue-runner/wiki/Pictures/win.png)

How the finish looks in the editor (XT9)

![Finish in editor with XT9 as damsel](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/Objects/finish_XT9.png)

How the finish looks in the editor (S1)

![Finish in editor with S1 as damsel](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/Objects/finish_S1.png)

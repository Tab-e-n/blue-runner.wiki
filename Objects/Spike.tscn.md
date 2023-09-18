Spike is a basic object that poses a threat to the player.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Spike.tscn`
Script | Spike.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Semi Dangerous
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Normal
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Selected

### Editable Properties

Property | Type
:---: | :---:
`scale` | Vector2
`z_index` | int
`color` | Color
`order` | int

### [[Edit Mode|Level-Editor#Edit]] Interactions

Spike has no edit mode interactions.

## Description

Despite what it's name might imply, spike has an appearence of two spinning sawblades, the larger and lighter colored blade spinning clockwise,
and the smaller and darker colored blade spinning counter clock wise.

When placing it in the editor, it also has a red circle on top, which indicates it's hitbox.

## Usage

Spike can be used as the primary obstacle in a level, since touching it is lethal.

Because of it's collision type, with precise spacing you are able to jump off of it.
Keep this in mind when designing a level with it.

Spikes should not be used to prevent players going out of bounds, you should use the [[KillFloor|KillFloor.tscn]] in those scenarios instead. 

## Trivia

- Spike.gd is the shortest script in sonic runner, being only 10 lines long with only 4 actually doing anything.

## Pictures

The back part of the saw.

![Saw 1](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/saw_1.png)

The front part of the saw.

![Saw 2](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/saw_2.png)

Spike used to be made out of 3 sprites. This sprite is currently unused.

![Unused Saw 3](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/saw_3.png)

Screenshot of a Spike in the Godot editor.

![Spike screenshot from the Godot editor](https://github.com/Tab-e-n/blue-runner/wiki/Pictures/spike_screenshot.png)

*This page was last updated with version 1.1.0*

![KillFloor](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/kill_floor.png)

KillFloor is a basic object that prevents the player from going to far out of bounds.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/KillFloor.tscn`
Script | *None*
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Dangerous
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

### [[Edit Mode|Level-Editor#Edit]] Interactions

KillFloor has no edit mode interactions.

## Description

In normal gameplay, KillFloor is invisible.

In the editor it takes the appearence of plane that fades out on the bottom and on it's sides.
It has a little stick on top, which indicates which way it is currently facing. It's effects are aplied in the opposite direction to which it faces,
so it should be facing towards the level, and not away from it.

## Usage

KillFloor should be used to prevent the player from going too far out of bounds.
It should only be used outside the level boundaries.
This doesn't mean that they cannot be obstacles, for example, they can be placed at the bottom of a pit, to kill a player if they fail a jump.

The KillFloor extends very far, way farther than the visuals imply, so placing multiple KillFloors next to each other won't be necceserary.
Even if the level is very long, just scaling up the KillFloor can suffice.

## Trivia

## Pictures


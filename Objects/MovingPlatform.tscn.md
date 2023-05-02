*This page was last updated with version 1.1.0*

![Moving Platform](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/moving_platform.png)

Moving Platform is a simple solid object. It is only solid from the top. If attached to a moving object, it can transfer its velocity onto the player.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/MovingPlatform.tscn`
Script | MovingPlatform.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Mover / Moving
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

Moving Platform has no edit mode interactions.

## Description

Moving Platform appears as a short but wide metal platform. In its center it has a core similar to the Spike.

## Usage

Moving platform can obviously be used as ground. It has its benefits over tiles, since you can more precisely set the height, whereas tiles only allow for certain chunks of height.
You can also put it on an object like a Spinning Arm, which can provide the player a boost, because the platform will give the player the momentum it has while its moving.

Unlike other objects, the Moving Platform cannot be rotated by being on another spinning object, and will always remain at the rotation the level designer set it to.

The player can also snap slightly to the surface when jumping from bellow. 

## Trivia

## Pictures

SpinningArm is an [[attachable|Attachables]] that can spin other items around it's center.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/SpinningArm.tscn`
Script | SpinningArm.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | No Collision
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Normal
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Selected

### Editable Properties

Property | Type
:---: | :---:
`z_index` | int
`color` | Color
`order` | int
`spin_time_frames` | int
`timer` | int
`direction` | bool
`lenght` | float
`attached_nodes` | Array

### [[Edit Mode|Level-Editor#Edit]] Interactions

Holding down the left mouse button and moving your mouse will change the lenght of the SpinningArm.

Holding down the right mouse button and moving your mouse will `timer`, which changes where the
arm starts.

## Description

SpinningArm takes the appearence of a metal beam. It spins around one end of the beam while having
another item on the other.

In the editor, SpinningArm gains a circle to represent where the spinning item will be, and also a small arrow at
the end of the beam to indicate in which direction it will spin.

## Usage

This objects main purpose is to spin around other objects, it does nothing on it's own.

You can use this objects spinning abilities to make more dangerous [[spikes|Spike.tscn]],
or to make a [[platform|MovingPlatform.tscn]] that spins around that the player must land on.

Also don't forget that attachables can attach to other attachables.

`spin_time_frames` defines the amount of frames it takes the arm to fully revolve once.
You can change `timer` to change where it starts in the revolution. The game runs at 60 fps.

`direction` sets the direction in which the arm spins.

`lenght` changes the lenght of the arm, making the spinning item spin farther away from or closer to the center.

## Trivia

## Pictures

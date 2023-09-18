
A track that moves other items around. Track is a [[attachable|Attachables]].

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Track.tscn`
Script | Track.gd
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
`time` | int
`is_a_loop` | bool
`time_internal` | int
`time_direction` | bool
`points` | PoolVector2Array
`attached_nodes` | Array

### [[Edit Mode|Level-Editor#Edit]] Interactions

Pressing the left mouse button will add a point to the track wherever the mouse is located.

Right click will remove the last point.

## Description

Track is invisible during gameplay.

In the editor, it appears as a teal box and line. The line represents the path attached will take
while they are moving. The start of the track is indicated by a point. The box only exist so you have something to select.

## Usage

If you want to make anything move and not just spin around, you need to use this object.

Items will move along the path at a set speed. Once they reach the end, they will change direction and go back,
unless `is_a_loop` is on, in which case they will snap to the beggining of the path. This can give the illusion of 
a closed loop if the end and start connect.

The time it takes for the item to get from start to finish is defined by `time`. `time` tells the track how long
the journey will be in frames, SR running a 60 frames per second. You can optionally start the item in medias res
by changing `time_internal`. You can also make the track start going in the opposite direction than normal by changing
`time_direction`.

Keep in mind that __the only way to make a path for the track is through the [[edit mode|Level-Editor#Edit]]__.

## Trivia

 - Originally, track's code was a part of [[Spike|Spike.tscn]], but got separated so other objects could also move.

## Pictures


GroundGeneric is an object whose main purpose is to make [[custom external images|ExternalImage.tscn]] have collision.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/GroundGeneric.tscn`
Script | GroundGeneric.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Solid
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
`completely_invisible` | bool

### [[Edit Mode|Level-Editor#Edit]] Interactions

GroundGeneric has no edit mode interactions.

## Description

GroundGeneric is invisible, and can only be seen when standing next to it, or on it.

In the editor it looks like a white transparent box.

## Usage

It's intended use is to make [[external images|ExternalImage.tscn]] in [[level groups|Level-Group]] solid, so you
can have custom ground. If this is how you are intending to use this object, `completely_invisible` should be turned
on, so GroundGeneric's doesn't appear over your textures.

It can also so be used as a boundary that prevents players from entering a specific area, without needing to kill them
or block that area off.

Since it is mostly invisible, players won't initially know it's there, so keep that in mind.

## Trivia

 - GroundGeneric was a remnant from plat that gained new purpose in v2.0.0.
 - Plat was entirely made out of GroundGeneric. Back then it was a white box.

## Pictures

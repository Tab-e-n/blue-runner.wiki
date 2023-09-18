![Booster](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/booster.png)

Booster is an object that propels the player left or right when touched.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Booster.tscn`
Script | Booster.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | *Area2D*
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
`boost_strenght` | int
`overwrite_momentum` | bool
`flip_direction` | bool

### [[Edit Mode|Level-Editor#Edit]] Interactions

Booster has no edit mode interactions.

## Description

## Usage

When you touch a booster, it launches you in the direction it is facing. The strenght of the launch is determined by the value of `boost_strenght`.
If the player is moving in the direction the booster is facing, and they are going faster than the boosters launch speed,
it will add some launch momentum to the players momentum, making them go even faster. If they are going the opposite direction, or `overwrite_momentum` is turned on, the booster will override the players momentum.

Booster's low profile makes it easy to miss, so keep that in mind when using it.

## Trivia

 - This object is inspired by Sonic the Hedgehog.

## Pictures

The boosters particle effect sprite sheet.

![Booster Effect](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/booster_effect.png)

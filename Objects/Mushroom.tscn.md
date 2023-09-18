![Mushroom](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/mushroom.png)

Mushroom.tscn is a object that launches the player in the direction it is facing.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Mushroom.tscn`
Script | Mushroom.gd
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

### [[Edit Mode|Level-Editor#Edit]] Interactions

Mushroom has no edit mode interactions.

## Description

Mushroom.tscn is an overgrown mushroom that glows from the underside. When touched, it slightly sparkles.

In the editor it has a yellow rectangle that represents its hitbox,
and a yellow line which shows how far it launches [[S1|S1_Character.tscn]].

## Usage

Whenever you touch the mushroom, it launches you towards the direction of its head. The strenght of the launch is determined by the size of the mushroom,
or by the value of `boost_strenght`. If the player is moving in the same direction in which the mushroom launches, and they are going faster than the mushrooms launch speed,
it will add some launch momentum to the players momentum, making them go even faster. If they are going the opposite direction, or `overwrite_momentum` is turned on, the mushroom will override the players momentum.

The player won't get launched farther if they hold down the jump button when the mushroom boosts them.
However, while on the ground and with a mushroom facing up, if you jump just before touching the mushroom, the jump and the lauch from the mushroom can combine into a higher launch. 

Since the hitbox is only on the head of the mushroom, the player can sometimes slide under it, if there is enough space.

## Trivia

 - The mushroom is a reference to the mushrooms from hollow night. Or at least, that is what my friend told me.

## Pictures

The particle that Mushroom uses when you touch it.

![Mushroom star particle](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/mushroom_star.png)

An old teaser of the Mushroom i sent to a classmate.

![Mushroom teaser](https://github.com/Tab-e-n/blue-runner/wiki/Pictures/7_mush.gif)

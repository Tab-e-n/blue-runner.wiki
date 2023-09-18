
Breakable glass is exactly what it's name says. Glass that breaks.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/BreakableGlass.tscn`
Script | BreakableGlass.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | Breakable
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

Breakable glass has no edit mode interactions.

## Description

Breakable glass takes form as yellow stained glass.

Upon breaking it flashes white and disappears.

Due to its programming, there is a limit to how much it can repeat. Once that limit is reached, it will repeat the last pixel
to fill out the remaining space.

## Usage

Breakable glass can be used to add extra flare to levels, however don't over use it as that
may end up in it becoming boring.

You can also use it to force specific moves to break it, giving you more
control on how a player approaches certain situations.

You can also make breaking the glass detrimental to the player, to force them to not use
moves that would break it, the choice is yours.

## Trivia

## Pictures

The full glass sprite.

![Breakable glass](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/stained_glass.png)

When the glass is breaking, it turns white. It does this using this sprite.

![Breakable glass when breaking](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/stained_glass_white.png)

Originaly glass shards flew out when it was broken, however i never managed to make it look ok so i scrapped it.

![Unused broken glass particle](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/stained_glass_particle.png)

An older version of glass.

![Old breakable glass](https://github.com/Tab-e-n/blue-runner/wiki/Pictures/stained_glass_white.png)

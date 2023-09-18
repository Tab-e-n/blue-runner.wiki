Collectible gives the palyer a bonus objective that they can pick up. Collecting enough of these in the main game can get you unique rewards.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Collectible.tscn`
Script | Collectible.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | *Area2D*
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Normal
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Selected

### Editable Properties

Property | Type
:---: | :---:
`z_index` | int
`order` | int
`id` | int
`unlock` | String

### [[Edit Mode|Level-Editor#Edit]] Interactions

Using the left button, you can change the id of the collectible.

## Description

A collectible appears as a small teal bolt. If it is a unlock, it is a teal key instead.

The collectible's hitbox is larger than the bolt / key, and in the editor the color of the hitbox changes with the collectible's id.

## Usage

Collectible should be used as a reward for an extra challenge that isn't required to beat the level.

You can also use it as an incentive for the player to do something, like if the level has a faster way of being completed,
but that way isn't very obvious, you could place a collectible there.

You should only have 3 collectibles in a level, one with each id, since otherwise collecting one collectible of an id will collect all others of the same id,
which might not be desireable. On the other hand, you can have as many different unlock keys in a level as you want.
(How to setup unlocks is more thoroughly explained [[here|Unlock Requirements]])

## Trivia

 - Mark that's bonus

## Pictures

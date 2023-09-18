![Player](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/Objects/Player.tscn.png)

This is the player object. Wherever you place this object is where the player character starts.
It contains code that is designed to handle generic player stuff like collision and recording replays,
anything that should be shared amongs the different characters. 

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Player/Player.tscn`
Script | Player.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | N/A
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Player
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Special

### Editable Properties

Property | Type
:---: | :---:
`color` | Color
`character_name` | String
`character_location` | String
`facing` | String

### [[Edit Mode|Level-Editor#Edit]] Interactions

Pressing the left mouse button will switch the direction in which the player is facing.

## Description

Player has no appearence of its own. Instead the object you see is the currently selected character object.

In the editor it usually takes the appearence of a gray head with a question mark on it. This is to indicate
that the character that will start the level is decided by the player. The character can also be set by the level
creator, in which case the player object will show the head of the set character.

## Usage

Wherever you place this object is where the player character starts. You should place it the start of the level.

Make sure that the character faces the current way when starting. By default, the player faces right, this can be
changed by changing the `facing` from "right" to "left".

# Ghost.tscn

![Ghost](https://github.com/Tab-e-n/blue-runner/blob/vanilla/Visual/Objects/Ghost.tscn.png)

Ghost is a derivative object from the player. When it is visible, it shows you a replay that you can race against.

#### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Player/Ghost.tscn`
Script | Player.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | N/A
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Ghost
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Special

#### Editable Properties

Ghost cannot be edited, only placed.

#### [[Edit Mode|Level-Editor#Edit]] Interactions

Ghost has no edit mode interactions.

### Description

Ghost has no appearence of its own. Instead the object you see is the character loaded from a replay, which is colored dark and made transparent.

In the editor it looks like a dark head that is transparent.

### Usage

You can't really use ghost in any unique way, you just place it down to make certain game mechanics work.

The only decision you have is if you wan't to place it in the level, or not. For most levels, you want it placed,
but if you are making a level that isn't focused on being a challenge, but rather a level thats more about story or atmosphere,
it might be distracting to have a ghost. It that scenario, you may wan't to leave it out.

Ghost's position doesn't matter.

## Trivia

 - This mechanic is taken from Trackmania.

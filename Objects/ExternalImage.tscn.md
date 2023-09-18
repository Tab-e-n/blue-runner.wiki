
ExternalImage loads a image that is not native to Sonic Runner.
This is a special object that only works when a level is in a [[level group|Level Groups]].

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/ExternalImage.tscn`
Script | ExternalImage.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | No Collision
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
`texture_filename` | String
`flip_h` | bool
`flip_v` | bool

### [[Edit Mode|Level-Editor#Edit]] Interactions

Once you type the filename of your texture, press left click while in edit mode to refresh
and load your new image.

## Description

If ExternalImage can't load it's picture, it becomes a small red X.
Otherwise it will show the picture it has loaded.

## Usage

ExternalImage can be used to add new decoration to levels, if the decor thats present doesn't suffice.

You can load any png image in the [[Level Group Editor|Level Group Editor]], and then just type the filename
of the image and ExternalImage should make it manifest it your level.

## Trivia

## Pictures

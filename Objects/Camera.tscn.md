
Camera is an object that handles whats show on the screen.
You see what in the place where the camera is located.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Camera.tscn`
Script | Camera.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | N/A
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Camera
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Camera

### Editable Properties

Property | Type
:---: | :---:
`limit_x` | Vector2
`limit_y` | Vector2
`zoom` | Vector2
`compatibility_mode` | bool

### [[Edit Mode|Level-Editor#Edit]] Interactions

When you hold down the left mouse button, you can change the zoom of the camera.

## Description

Camera is comprised of many different parts.

If the timer options is turned on in the options, the camera shows an onscreen timer.

When you beat a level, camera shows the ui that pops up at the end of levels.

If compatibility mode is turned on,
the camera will gain two borders one the side that make the aspect ratio 4:3.
This exist to not break old levels after the screen size increased from 4:3 to 5:3.

In the editor, camera is represented with a camera icon where it's center is, a blue rectangle
showing what the camera sees, and a green rectagle showing the camera boundaries.

## Usage

Camera isn't just "used" its "required". Most of the game's important features cannot function
without it. It is just as important as the player object for the game.

The main thing you can define using the camera is the camera boundary,
which is also one of the most confusing things in the editor to use.
To define the boundaries we use the `limit_x` and `limit_y` properties.

Where the camera is pointing at is determined by the position of the player.
If it can, it put's the player in the center of the screen. However, if the players
position is farther than the boundaries, the camera will stay at the boundary.

`limit_x` defines the boundaries horizontally, with `limit_x x` being the left
boundary and `limit_x y` being the right boundary. The camera won't go farther that
`limit_x x` left, and won't go farther than `limit_x y` right. `limit_y` are vertical
boundaries, with `limit_y x` being the top boundary and `limit_y y` being the bottom
boundary. The camera won't go farther that `limit_y x` up, and won't go farther than
`limit_y y` down. `limit_y y` and `limit_x y` take priority over their contemporaries.

You can also use `zoom x` and `zoom y` to size the area thats being projected to the screen.

`compatibility_mode` was made to not break older levels which were built for a 4:3 aspect ratio.
You can use this if you like the 4:3 ratio.

The position where the camera starts can effect backgrounds, so keep it in mind if you are
customizing it.

## Trivia

 - Finish doesn't actually send you to a new level, instead the camera does it.

## Pictures

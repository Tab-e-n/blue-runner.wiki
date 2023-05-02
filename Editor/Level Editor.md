*Not to be confused with the [[Sonic Runner Editor|Sonic Runner Editor]]*

*This page was last updated with version 1.1.0*

The Level Editor is one part of the [[Sonic Runner Editor|Sonic Runner Editor]].
It's purpose is for making levels for SR.

*This page assumes that the user has default keybindings.*

## UI

The level editor is primarily controled by the mouse, with some optional keyboard shortcuts.
Clicking on the level can do many different actions, depending on the [[editor mode|Level-Editor#Editor-Modes]].

### The Cursor

The cursor show the currently selected item. If you are in the tiles tab, the cursor will snap to the tilemap and a small grid will also be attached to the cursor.

### Place Panel

The place panel is located on the top of the screen. You can open more of the panel by pressing the external button with arrows, or by pressing Alt+P.

On the left side of the panel, there lies the buttons to switch tabs on top, and buttons to switch to some of the [[editor modes|Level-Editor#Editor-Modes]] on the bottom.
There are three different tabs corresponding to the three types of items:

 - Tiles
 - Objects
 - Decor

On the right side of the panel, there are two other buttons, the top one toggling the ability to favorite items, and the bottom one opening the [[items panel|Level-Editor#Items-Panel]].
When the favorite button is pressed, and you select an item, it will add the item to your favorite list. Favorited items show up on the bottom row of the place panel,
so you can have access to them even when it isn't focused. You can have max 8 favorited items per tab.

In between these two sides are all the recent and favorited items. Pressing on one of these will select it.

### Edit Panels

The edit panels are located on the right side of the screen, if they aren't currently blocked by the items panel.
There are 3 different edit panels:

 - Item Edit Panel
 - Tile Edit Panel
 - Layer Edit Panel

#### Item Edit Panel

This panel is active when you have a decor or object selected, and can be focused by pressing Alt+E. It allows you to edit the items properties.

Property | What it is
:---: | :---:
`scale` | The size of the object.
`rotation` | The objects rotation.
`z_index` | Objects with a higher `z_index` will be rendered in front.
`color` | The objects color.
`order` | Objects with a higher `order` will be rendered in front of objects with the same `z_index`. Objects with a higher `order` will also be processed after lower `order` objects.

If the current tab is decor, it will also have:

Property | What it is
:---: | :---:
`flip_h` | Is the decor horizontaly flipped.
`flip_v` | Is the decor verticaly flipped.

If the current tab is objects, there will be an additional ... button, that when pressed will bring up object specific properties that can be edited.

#### Tile Edit Panel

This panel is active when you have a tile selected, and can be focused by pressing Alt+E.
It allows you to select the tiles different permutations.

It also allows you to change the sublayer. Since two tiles can't share the same space in one layer, you'll need to switch the sublayer to be able to layer tiles on top of each other.
Sublayers with a higher numbers are in front of the sublayers with lower numbers.

#### Layer Edit Panel

This panel can become active by double clicking a layer in the [[place panel|Level-Editor#Place-Panel]], or by pressing Alt+L.

Here you can change the `scale` and `color` of the 4 layers that the level editor has.

### Item Panel

The item panel is located on the right side of the screen when it is opened.
It can be opened by pressing the ... button in the [[place panel|Level-Editor#Place-Panel]], or by pressing Alt+I.

In this panel, you can select from every tile, object or decor that is currently available.
The long button on top changes the current directory for objects and decor.
You can scroll through the items with the scrollbar on the left if there are enough items.

### File Panel

The file panel is located on the left side of the screen.
It can be opened by pressing the button on the left of the screen, or by pressing Alt+F.

On the top of the panel, there is the exit level editor, create new level, load level and save level buttons in this order.
Other things in the file panel specify important information about the level.

Column | What it is
:---: | :---:
Name | Name of the level.
Creator | Who made the level.
Official | Determines if SR only says the creators name or if it thanks them for making the level.
Icon | What icon the level uses in the level select.
Base | What color scheme does the base have under the level icon.
Tileset | What tileset the level uses. If you change this mid creating a level, it can mess up the level.
BG | What background does the level use.

You can set the defaults for all of these in the options.

### Information

The bottom of the screen contains some info about the level editor.

On the left side, it has the current camera zoom and at what position is the mouse in the level.
If additional info is turned on this gets expanded to also include the point the camera is looking at, the size of the window and mouse position inside the window.

On the right side, you can see the currently selected object and the last action that was done to the level.

## Editor Modes

The level editor has many different modes which change what it does when you click with the mouse.

With the exeption of Edit and Transform, in all other modes holding the right mouse button
will move you in the level.

### Move

This mode is active when no other mode is active, or when you hold Z.
You can also deactive any mode from the place panel by pressing Ctrl+M,
which will make this mode active by proxy.

When holding the left mouse button, you can change the zoom of the level.

### Paint

This mode can be actived by pressing the button that has a paint brush on it, or by pressing Ctrl+A.

When you press the left mouse button, you will place the current item into the level.
Objects and decor are only placed once per click, tiles are placed whenever you are holding left click down.

### Erase

This mode can be actived by pressing the button that has a eraser on it, or by pressing Ctrl+X.

When you click with the left mouse button on an item, you will remove an item from the level.
Tiles are removed continually when you are holding the button down, objects and decor are not.

### Pick

This mode can be actived by pressing the button that has a cog on it, or by pressing Ctrl+C.

When you click with the left mouse button on an item, the selected item will become that item you clicked on with all of it's values.

### Attach

This mode is special, in that it isn't a seperate mode, but rather a modification of Paint, Erase and Pick. You can active it by pressing Ctrl+J

Attach Paint Mode will add the object to the closest attachable.

Attach Erase Mode will remove an object from the closest attachable.

Attach Pick Mode will pick an object from the closest attachable.

If you don't know what attachables are, look [[here|Attachables]].

### Transform

Transform is active when you are holding down the R key, while you are in the objects or decor tab.

When holding left click, you can scale the current item by dragging the mouse up or down.

When you hold right click, the current item will stop in place and rotate to face towards the cursors position.

### Edit

Edit is active when you are holding down the E key. This mode is only available in the objects tab.

What it does changes depending on the object. You can read about the things edit mode can do to a specific object
in the objects wiki page. A list of all objects can be found [[here|List-of-Game-Objects]].

## Layers

You can select four different layer through the place panel, those being:

 - background
 - back
 - center
 - front

Out of these layers, background is the furthest back and front is the furthest in front.
Only the center layer has collision. Every layer also has its own color and scale that can be set with the [[layer edit panel|Level-Editor#Layer-Edit-Panel]].

## Default Shortcuts

`Escape` - Return to main menu.

`Ctrl+S` - Quick save level.

`Ctrl+Shift+S` - Save level with popup.

`Ctrl+L` - Load level.

`Ctrl+N` - Create new level.

`Ctrl+H` - Hide the GUI.

`Ctrl+G` - This toggles grid snap. If it is on, objects and decor will snap to positions that are the multiples of 16.

`Ctrl+1` - Background layer.

`Ctrl+2` - Back layer.

`Ctrl+3` - Center layer.

`Ctrl+4` - Front layer.

`Ctrl+M` - Unselect other modes (Switch to [[move mode|#Move]]).

`Ctrl+A` - Switch to [[paint mode|#Paint]].

`Ctrl+X` - Switch to [[erase mode|#Erase]].

`Ctrl+C` - Switch to [[pick mode|#Pick]].

`Z` - [[Move mode|#Move]].

`Ctrl+Z` - Reset zoom to game camera zoom.

`R` - [[Transform mode|#Transform]].

`Ctrl+R` - Reset scale and rotation.

`Alt+R` - Randomly scale and rotate.

`E` - [[Edit mode|#Edit]].

`Ctrl+J` - [[Attach mode|#Attach]].

`Alt+T` - Switch to the tiles tab.

`Alt+O` - Switch to the objects tab.

`Alt+D` - Switch to the decor tab.

`Alt+F` - Focus the file panel.

`Alt+L` - Focus the edit layers panel.

`Alt+I` - Focus the items panel.

`Alt+E` - Focus the edit panel.

`Alt+P` - Focus the place panel.

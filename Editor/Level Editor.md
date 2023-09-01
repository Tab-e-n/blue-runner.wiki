*Not to be confused with the [[Sonic Runner Editor|Sonic Runner Editor]]*

The Level Editor is one part of the [[Sonic Runner Editor|Sonic Runner Editor]].
It's purpose is to help with making levels for SR.

*This page assumes that the user has default keybindings.*

## UI

The level editor can be primarily controled by the mouse, with some optional keyboard shortcuts.
Most actions can be performed by clicking on the level, which actions are performed depends on the current [[editor mode|Level-Editor#Editor-Modes]].

### The Cursor

The cursor shows the currently selected item. If you are in the tiles tab, the current item will snap to the tilemap and a small grid will be shown near the cursor.

### Place Panel

The place panel is located on the top of the screen. You can open more of the panel by pressing the protruding button with arrows, or by pressing Alt+P.

On the left side of the panel, you can find the buttons to switch tabs on top, and buttons to switch [[editor modes|Level-Editor#Editor-Modes]] on the bottom.
There are three different tabs corresponding to the 3 types of items:

 - Tiles
 - Objects
 - Decor

The buttons next to these allow you to switch the current [[layer|Level-Editor#Layers]].

On the right side of the panel, there are two other buttons, the top one toggling the ability to favorite items, and the bottom one opening the [[item catalogue|Level-Editor#Item-Catalogue]],
where you can select items.

In the middle of the panel are recent and favorited items. Pressing on one of these will select it.

When the favorite button is pressed, and you can select an item to favorite it. Favorited items get pushed to the bottom row of the place panel,
so you can have access to them even when the panel has retracted. You can have a maximum of 8 favorited items per tab.


### Edit Panels

The edit panels are located on the right side of the screen, if they aren't currently being blocked by the item catalogue.
There are 3 different edit panels, and only one can be seen at a time. The 3 panels are:

 - Item Edit Panel
 - Tile Edit Panel
 - Layer Edit Panel

#### Item Edit Panel

This panel is active when you have an object or decor selected, and can be manually brought out by pressing Alt+E, if it isn't out. It allows you to edit properties of the selected item.
All objects and decor share these properties:

Property | What it is
:---: | :---:
`scale` | The size of the item.
`rotation` | The item's rotation.
`z_index` | Items with a higher `z_index` will be rendered in front.
`color` | How the item is tinted.
`order` | Items with a higher `order` will be rendered in front of objects with the same `z_index`. Objects with a higher `order` will also be processed after lower `order` objects.

If the current item is decor, it will also have:

Property | What it is
:---: | :---:
`flip_h` | Is the decor horizontaly flipped.
`flip_v` | Is the decor verticaly flipped.

If the current item is an object, there will be an additional button with "..." on it. Pressing it will bring up object specific properties that can be edited.

#### Tile Edit Panel

This panel is active when you have a tile selected, and can be focused by pressing Alt+E.
It allows you to rotate and flip the currently selected tile.

It also allows you to change tile sublayers. Since two tiles can't share the same space in one layer, you'll need to use different sublayers to be able to layer tiles on top of each other.
Sublayers with higher numbers are in front of the sublayers with lower numbers.

#### Layer Edit Panel

This panel gets pulled up by clicking a already selected layer in the [[place panel|Level-Editor#Place-Panel]], or by pressing Alt+L.

Here you can change the `scale` and `color` of the 4 layers that the level editor has. [[More about layers later|Level-Editor#Layers]].

### Item Catalogue

The item catalogue shares its location with the edit panels on the right side of the screen.
It can be opened by pressing the "..." button in the [[place panel|Level-Editor#Place-Panel]], or by pressing Alt+I.

Here, you can select from every tile, object or decor that is currently available.
The accordion on top can change the current directory for objects and decor.
You can scroll through the items with the scrollbar on the left.

### File Panel

The file panel is located on the left side of the screen.
It can be opened by pressing the button with a small file icon on it, or by pressing Alt+F.

The top of the panel has buttons to go back to the main menu of the editor, to create new level, to load a level, to save the current level and to playtest the level. The buttons are positioned in the order that they were listed.
Other notable things in the file panel can specify important information about the level:

Column | What it is
:---: | :---:
Name | Name of the level. (Not the same as the filename)
Creator | Who made the level.
Official | Determines how the creators name is presented, depending on the level groups author.
Icon | What icon the level uses in the level select.
Base | What color scheme does the base when completed, locked etc.
Tileset | What tileset the level uses. If you change this mid creating a level, it can mess up the level.
BG | What background does the level use.

For all of these you can specify the default info in the options.

### Additional On Screen Information

The bottom of the screen contains some info about the state if the level editor.

On the left side, it has the current camera zoom and what position is the mouse pointing at.
If "additional info" is turned on this gets expanded to also include the point the camera is looking at, the size of the window and mouse position inside the window.

On the right side, you can see the selected object's path and the last action that was done to the level.

The middle contains the current editor mode. Depending on the mode, the screen border may be outlined with the modes color.

## Editor Modes

The level editor has many different modes in can be in. These modes determine what you can do.

With the exeption of Edit and Transform,
in all modes holding down the right mouse button and moving the mouse
will move your point of view in the level.

### Move

This mode is active when no other mode is active, or when you hold Z.
You can deactive any mode from the place panel by pressing Ctrl+M,
which will make this mode active by proxy.

When holding the left mouse button, you can change the zoom of the level.

### Paint

This mode can be actived by pressing the button that has a paint brush on it, or by pressing Ctrl+A.

When you press the left mouse button, you will place the current item into the level.
Objects and decor are placed when you click, but tiles are continuously placed when you hold down left click.

### Erase

This mode can be actived by pressing the button that has a eraser on it, or by pressing Ctrl+X.

When you click with the left mouse button on an item, you will remove an item from the level.
Tiles are removed continuously when you hold down left click, but objects and decor must be removed individually.

### Pick

This mode can be actived by pressing the button that has a cog on it, or by pressing Ctrl+C.

When you click with the left mouse button on an item in the level, you will copy that item and get it as a new selected item.

### Attach

This isn't a mode by itself, but rather a modification of Paint, Erase and Pick. This becomes active when you press Ctrl+J
and changes Paint, Erase and Pick into:

 - Attach Paint Mode - placed items are added to the closest attachable instead of the level.
 - Attach Erase Mode - allows the removal of items from attachables.
 - Attach Pick Mode - allows you to copy an item from attachables.

If you don't know what attachables are, look at [[their dedicated page|Attachables]].

### Transform

Transform is active when you hold down the R key. You must be in the objects or decor tab to use this mode.

When holding left click, you can scale the current item by dragging the mouse up or down.

When you hold right click, the current item will stop in place and rotate to face towards the cursor.

### Edit

Edit is active when you are holding down the E key. This mode is only available in the objects tab.

What it does changes depending on the object. You can read about edit modes effects on objects
in an objects wiki page. [[A list of all official objects|List-of-Game-Objects]].

## Layers

You can select four different layers through the place panel, those being:

 - background
 - back
 - center
 - front

Out of these layers, background is the furthest back and front is the furthest in front.
Only the center layer has collision. Every layer can have its own scale set and be tinted through the [[layer edit panel|Level-Editor#Layer-Edit-Panel]].

## Shortcuts

Shortcuts can be changed in the options. Here are the defaults:

`Escape` - Return to main menu.

`Ctrl+S` - Quick save level.

`Ctrl+Shift+S` - Save level with menu.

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

`Alt+I` - Focus the item catalogue.

`Alt+E` - Focus the edit panel.

`Alt+P` - Focus the place panel.

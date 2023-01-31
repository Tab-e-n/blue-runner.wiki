[](https://github.com/Tab-e-n/blue-runner/labels/mods)
*This page was last updated with version 1.0.0*

`editor_properties` is a list that contains object information, that tells the editor what it should do with an object, among other things.
Every object in the editor has `editor_properties`. 

## `object_path`

## `object_type`

*Example:* `"object_type" : "camera",`

`"object_type"` values:

 - "normal"
 - "player"
 - "ghost"
 - "finish"
 - "camera"
 - "bg"

Normal type objects can be placed multiple times per level, but every other object type can only appear once.
Most objects have the normal object type.

Some object types have special rules that they need to follow. Unlike in SR, these rules are relatively minor.

### Player Objects

Player objects, as the name implies, are objects that represent the person who plays the game.

They require a String variable `character_name`.

### Ghost Objects

Ghost objects are representations of replays that the player can race against. They have no special restrictions.

### Finish Objects

Finish objects represent the end of a level. They have no special restrictions.

### Camera Objects

Camera objects tell the game what to render. Camera objects also influence backgrounds depending on where they are placed.

They require a Vector2 variable `zoom`, which should determine how zoomed in or out the camera is.

### BG Objects

BG Objects are level backgrounds. Unlike other objects, editor BGs can and should be directly copied from SR.
BG objects should always be in the `/Objects/Backgrounds/` folder.

They require the methods `ready_up(Node2D)` and `update_self(Vector2)`.

## `layer`

*Example:* `"layer" : "bg",`

`"layer"` values:

 - "selected"
 - "bg"
 - "special"
 - "camera"

When layer is equal to selected, it basicaly means that the object will go into one of the 4 layers that you can choose in the editor:

 - background
 - back
 - center
 - front

*Out of these layers, background is the furthest back and front is the furthest in front.*
*Only the center layer has collision.*

The other layer options will put the object outside of the level editors reach, unless the object is of a special object type.
For normal objects always use the selected layer.

## `rect`

## `editable_properties`

## `unchangeable_properties`

## `attachable`
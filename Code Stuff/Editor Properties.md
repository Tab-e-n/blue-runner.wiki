*This page was last updated with version 1.1.0*

`editor_properties` is a list that contains object information, that tells the editor what it should do with an object, among other things.
Every object in the editor has `editor_properties`. 

*Example from Waterfall.tscn:*

```
var editor_properties : Dictionary = {
	"object_path" : "res://Objects/Decor/Waterfall.tscn",
	"object_type" : "normal",
	"layer" : "selected",
	"rect" : Rect2(0, 0, 36, 256),
	"editable_properties" : {
		"frame" : [TYPE_INT, 0, 11, 1]
	},
	"unchangeable_properties" : {
		"scale" : false,
		"rotation" : false,
		"z_index" : false,
		"color" : false,
		"order" : false,
	},
	"attachable" : false,
}
```

## `"object_path"`

`"object_path"` stores the location of the object in the filesystem.
It is needed by the editor so it can make copies of the object.

## `"object_type"`

`"object_type"` values:

 - `"normal"`
 - `"player"`
 - `"ghost"`
 - `"finish"`
 - `"camera"`
 - `"bg"`

Normal type objects can be placed multiple times per level, but every other object type can only appear once.
Most objects have the normal object type.

Some object types have special rules that they need to follow. Unlike in SR, these rules are relatively minor.

### Player Objects

Player objects, as the name implies, are objects that represent the person who plays the game.

They require a String variable `character_name`. It doesn't have to be editable.

### Ghost Objects

Ghost objects are representations of replays that the player can race against. They have no special requirements.

### Finish Objects

Finish objects represent the end of a level. They have no special requirements.

### Camera Objects

Camera objects tell the game what to render. Camera objects also influence backgrounds depending on where they are placed.

They require a Vector2 variable `zoom`, which should determine how zoomed in or out the camera is.

### BG Objects

BG objects are level backgrounds. Unlike other objects, editor BGs can and should be directly copied from SR.
BG objects should always be in the `/Objects/Backgrounds/` folder.

They require the methods `ready_up(Node2D)` and `update_self(Vector2)`. You can read more about how to make a BG object [[here|Custom-Background-Objects]].

## `"layer"`

`"layer"` values:

 - `"selected"`
 - `"bg"`
 - `"special"`
 - `"camera"`

When layer is equal to selected, it basicaly means that the object will go into one of the 4 layers that you can choose in the editor:

 - background
 - back
 - center
 - front

The other layer options will put the object outside of the level editors reach, unless the object is of a special object type.
For normal objects always use the selected layer.

## `"rect"`

`"rect" : Rect2(OFFSET_X, OFFSET_Y, SIZE_X, SIZE_Y),`

This property determines the bounding box of the object. It's used by the editor to check if the object gets selected when the user is trying to pick or remove an object.

The values of `Rect2` are all in pixels. The bounding box is then a rectangle the size of SIZE_X and SIZE_Y centered on the point OFFSET_X OFFSET_Y.
There is currently no way to make a bounding box that isn't a rectangle or square.

## `"editable_properties"`

## `"unchangeable_properties"`

```
"unchangeable_properties" : {
	"scale" : BOOL,
	"rotation" : BOOL,
	"z_index" : BOOL,
	"color" : BOOL,
	"order" : BOOL,
},
```
*BOOL is either false or true.*

This list dictates which of the 5 universal properties the user can edit through the [[edit panel|Level-Editor#Item-Edit-Panel]].
If a property on this list is set to true, it cannot be edited.

## `"attachable"`

`"attachable"` values:

 - `true`
 - `false`

This property determines if the object is an attachable. You can read more about these types of objects [[here|Attachables]].
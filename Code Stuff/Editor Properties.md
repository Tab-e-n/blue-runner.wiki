*This page was last updated with version 1.1.0*

`editor_properties` is a list of object information, which tells the SR level editor how it should handle the object, among many other things.
Every object in the editor has `editor_properties`. 

*Example from Waterfall.tscn:*

```
var editor_properties : Dictionary = {
	"description" : "A waterfall decoration.",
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

## `"description"`

`"description"` is a short description of what the object is a what to do with it.
When the player presses the hint button in the bottom right, the level editor will display this text.

This is currently the only property that you can omit from `editor_properties`.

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

Player objects, as the name implies, are objects that represent the player.

Their code needs to have a String variable `character_name`. It isn't required to make this variable editable.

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

When layer is set to selected, it basicaly means that the object will go into one of the 4 layers that you can choose in the editor:

 - background
 - back
 - center
 - front

The other layer options will put the object outside of the level editors reach, unless the object is of a special object type.
Those layers should be reserved for objects with special object types; for normal objects always use the selected layer.

## `"rect"`

`"rect" : Rect2(OFFSET_X, OFFSET_Y, SIZE_X, SIZE_Y),`

This property determines the bounding box of the object. It's used by the editor to check if the object gets selected when the user is trying to pick or remove an object.

The values of `Rect2` are all in pixels. The bounding box is then a rectangle the size of SIZE_X and SIZE_Y centered on the point OFFSET_X OFFSET_Y.
There is currently no way to make a bounding box that isn't a rectangle or square.

## `"editable_properties"`

```
"editable_properties" : {
	PROPERTY_NAME : [TYPE, MIN, MAX, STEP]
},
```

This dictionary dictates any object specific properties you want the user to be able to edit. When instancing a new object from the selected object,
the editor will only copy values from the selected object that are defined in this dictionary.

PROPERTY_NAME should be the name that you gave to the variable. So if you have a variable named for example `disappear_timer` this should be `"disappear_timer"`.

TYPE should be one of the [Godot variant type constants](https://docs.godotengine.org/en/3.2/classes/class_%40globalscope.html#enum-globalscope-variant-type), depending on what data type the variable is.
The currently supported data types are:

 - TYPE_INT
 - TYPE_REAL
 - TYPE_VECTOR2
 - TYPE_VECTOR3
 - TYPE_COLOR
 - TYPE_STRING
 - TYPE_BOOL

TYPE also supports TYPE_NIL. If TYPE is TYPE_NIL, the [[edit panel|Level-Editor#Item-Edit-Panel]] will say that the property can't be edited directly.
This should be used for properties that aren't supported, but which you still want a new object to have from the selected object.

MIN, MAX and STEP only have an effect if the TYPE is TYPE_INT, TYPE_REAL, TYPE_VECTOR2 or TYPE_VECTOR3.
For TYPE_INT, MIN, MAX and STEP should be integers.

MIN sets the minimal value of the property and MAX sets the maximal value of the property. If they are the same, there will be no limit.

If STEP is greater than zero, the value will be rounded to a multiple of STEP.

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

This dictionary dictates which of the 5 universal properties that all objects share can the user edit through the [[edit panel|Level-Editor#Item-Edit-Panel]].
If a property on this list is set to true, it cannot be edited.

## `"attachable"`

`"attachable"` values:

 - `true`
 - `false`

This property determines if the object is an attachable. You can read more about attachables [[here|Attachables]].
This is a list of all the different Collision Types SR uses. If custom objects can collide with the player,
(ig. it is a PhysicsBody2D in Godot)
the binary numbers should be used to set the `collision_layer` and `collision_mask` appropriately,
so that the player can respond in the desired manor. You can use other bitmasks that are not listed here, however it
can have unintended side effects when i decide to give the player special reactions to those bitmasks.

*Sometimes, an objects collision type will be listed as "Area2D", since they aren't a PhysicsBody2D. These objects detect the player, but the player doesn't collide with them.*

### 00000 No Collision

Object won't have collision.

### 10000 Solid

The object has collision. The player will not have any special reaction to touching it, unless the objects code is made to do something to them.

### 11000 Breakable

The object has collision. When the player has `break_breakables` turned on and collides with this object, the player will set the objects `break_active` to true and `break_position` to the players position.
The object should disable it's collision and disappear, as if it was broken.

Example objects: [[BreakableGlass|BreakableGlass.tscn]]

### 10010 Mover / Moving

The object has collision. The player gains additional momentum when touching this object.

### 00100 Dangerous

If the player collides with this object, it will go into the fail state.

Example objects: [[KillFloor|KillFloor.tscn]]

### 01100 Semi Dangerous

If the player collides with this object, it will go into the fail state.

Depending on the character and with precise spacing, you are able to jump off these objects, and the player object won't consider it as touching them.
This was a bug in plat that effected all objects, but it was turned into a feature that can be toggled on or off.

Example objects: [[Spike|Spike.tscn]]

### 00011 Teleporter

If the player collides with this object, the player will stop moving and stop recieving input. The player will then call the object's `teleport()` method with these parameters:

```
teleport(TIMER, COLLECTIBLE, UNLOCK, RECORDING)

TIMER = When the player collided with the object.
COLLECTIBLE = A list of collectibles the player collected.
UNLOCK = A list of unlocks the player collected.
RECORDING = A recording of the player.
```

The object can then do whatever it sees fit with this information.


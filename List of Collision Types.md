*This page was last updated with version 1.0.0*

This is a list of all the different Collision Types SR uses. If custom objects can collide with the player,
the binary numbers should be used to set the collision_layer and collision_mask appropriately,
so that the player can respond in the desired manor.

### 00000 No Collision

Object won't have collision.

### 10000 Solid

### 10001 Breakable

### 00100 Dangerous

If the player collides with this object, it will go into the dead state.

### 01100 Semi Dangerous

If the player collides with this object, it will go into the dead state.

With precise spacing, you are able to jump off these objects, without touching them. This was a bug in plat that effected all objects,
but it can be toggled on or off.

### 00011 Teleporter

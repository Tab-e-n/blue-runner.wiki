Attachables are special kinds of objects that have the [[editor property|Editor-Properties]] `attachable` set to true.
An attachable is basically an object that can have other objects attached to it, hence the name.

In the godot editor, you can "attach" nodes however you like, but when i was making the level editor,
I opted to not allow the same amount of freedom, because i thought my implementation would be poorly made
with my skills at the time. Even then this more limited version still took a good chunk of time to
make work.

### SR Attachables

 - [[Track.tscn|Track.tscn]]
 - [[SpinningArm.tscn|SpinningArm.tscn]]

## Custom Attachables

If you want to make a custom attachable, it is not actually that difficult.
You can just make an node in godot that designed to have other nodes added upon it.
(for example: a node that moves around but is invisible, so you can make other nodes that don't move on their own move)

Then, the editor version is required to have:

 - An array `attached_nodes` which will store every node you attached to this object.
 - The methods `attached(Node2D)` and `detached(Node2D)`.

The methods are called when the user tries to attach or detach an item from the object,
and control what the object does with the items.
At minimum the methods should add or remove the node from `attached_nodes`.

*Example:*

```
func attached(node : Node2D):
	attached_nodes.append(node)
	node.position -= position

func detached(node : Node2D):
	attached_nodes.erase(node)
```

This is the minimum required code, because the editor adds the new item as a child node by itself, and you are only required to track them,
so they don't get lost. The second line in `attached()` is there because otherwise the attached object would be misaligned when placed.

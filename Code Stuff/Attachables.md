*This page was last updated with version 1.1.0*

Attachables are special kinds of objects that have the [[editor property|Editor-Properties]] `attachable` set to true.
An attachables basicaly is an object, that can have other objects attached to it, hence the name.

### SR Attachables

 - [[Track.tscn|Track.tscn]]
 - [[SpinningArm.tscn|SpinningArm.tscn]]

## Custom Attachables

Your custom attachable should have a these three things:

 - An array `attached_nodes` which will store every node you attached to this object.
 - The methods `attached(Node2D)` and `detached(Node2D)`.

The methods are called when the user tries to attach or detach a node from the object,
and control what the object does with the nodes.
At minimum the methods should add or remove the node from `attached_nodes`.

*Example:*

```
func attached(node : Node2D):
	attached_nodes.append(node)
	node.position -= position

func detached(node : Node2D):
	attached_nodes.erase(node)
```

*The second line in `attached()` is there because otherwise the position of the attached object would be incorrect.*

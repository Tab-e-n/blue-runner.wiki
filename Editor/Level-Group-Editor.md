
The Level Group Editor is a part of the [[Sonic Runner Editor|Sonic Runner Editor]].
It helps with the making of [[Level Groups|Level Group]].

This editor is predominantly controled by the mouse. There is no need to save since the editor saves your
group automatically.

On the top panel are located setting and buttons related to managing the level group,
while at the bottom is everything pertaining to individual level managment.

## Top Panel

The top panel has every setting related to the group in it.
On the left of the top panel are located three buttons:

 - Exit button on top, looks like a exit door.
 - New group button in the middle, looks like a file with a plus on it.
 - Load group button at the bottom, looks like a file with lines on it.

These all do the respective things they are named after.

On the right you can find toggleable buttons that switch between a few submenus the top panel has.

 - Group Settings button on top, looks like a cog.
 - Group Sprites button in the middle, looks like a paintbrush.

When none of these buttons are toggled, the level groups title and logo can be seen, with a
button next to them to refresh the sprites if needed. **Currently there is no way to edit the logo or title through the editor.
This must be done manually.**

The level group settings enable you to edit some information about the level group. You can edit the name of the level groups author and
if SR should show who made it on the left, the groups [[unlock requirements|Unlock-Requirements]] in the middle,
and the group's background and ui color on the right.

The level group sprites shows you a preview of all the sprites levels inside of the level group can access using [[ExternalImage|ExternalImage.tscn]].
You can import new images by pressing the button with a plus on it. All images must be in the png format, SR won't load them otherwise.

## Bottom

The bottom of the editor is dedicated to editing the info of levels in the level group.
On the left you can select any level out of the 20 slots for level you have.

Once you have a level selected, the right allows you to edit the name, creator, icon and base
of the level if they aren't what you want. Above these you can edit the slots [[unlock requirements|Unlock-Requirements]], and
change what level that the slot takes you to.

Slots that don't have a level in them are unselectable in SR and appear gray with a question mark
on them. **You can't change the icons or bases of empty slots to fit with other levels bases and icons.**

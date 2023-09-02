
Level groups are sets of levels. Level group show up in Sonic Runner when
you are selecting levels, and are basically used to group levels together.
They allow to control how levels are accessed and presented in the level select screen.

There is no limit on how many levels can be in a level group, however only up to 20 levels
can be selected from the menu.

Level groups also have info about the author. This can be hidden so it isn't in the level select screen.

## Appearence of a Level Group

### Background

Level Groups can have backgrounds.

Backgrounds for level groups are shared with levels, but unlike levels,
you cannot edit them. They will always use their default appearence.

### Logo

Every group can have it's own logo when selecting it. In the folder where the
group is saved, you can add a png named "logo.png" and SR will load it.

### Title

Every group can have it's own title above where the levels. In the folder where the
group is saved, you can add a png named "title.png" and SR will load it.

### UI Color

Groups can have their own color that tints certain UI elements, like the level info panel
on the left, and the group completion in the top right.

## Level Statistics

Groups track how much you completed them. They track how many of the groups levels you had beaten,
how many you have par-ed, how many you have unlocked and how many bonuses you collected.

All of these statistics are displayed in the top right.

### Group Completion

Next to the statistics is the group completion bar.
It shows you how much of the group you've completed in a percentage.

For group completion, the total percentage is calculated with:

$\frac{b + p + u + b_p}{2n + n_u}$

Where $n$ is the number of levels, $n_u$ is the number of levels to be unlocked, $b$ number of beaten levels,
$p$ number of par-ed levels, $u$ number of unlocked levels and $b_p$ number of beaten levels that have no par time.

## Unlocks

The level group and the levels in it can be set to only be available after certain [[unlock requirements|Unlock-Requirements]] are met.
[[Unlock requirements|Unlock-Requirements]] are discussed more on their page.

## Custom Images in Levels

Every level group has their own folder where they can store images. These images can then
be loaded as decor into levels using [[ExternalImage|ExternalImage.png]].

Although this is a far cry from full on mod support, level groups are the current best way
to make anything resembling mods without the need for a seperate executable.
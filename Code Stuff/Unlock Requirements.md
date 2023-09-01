Sonic Runner has a universal unlock system. What that basically means is, everything
that can get unlocked uses the same system of unlock requirements, so you don't need to
learn a new system for setting up unlocks for character, level groups or levels.

An unlock requirement has three values:

 - The unlock type
 - The first parameter
 - The second parameter

## Unlock Types

There are seven different unlock types. Unlock types determine what the game checks, and
depending on the parameters, decides if an unlock gets unlocked or not. Unlock type is always
the first value out of the three, and is always an int from 0 to 6. The 7 unlock types are:

 - [[Always unlocked|Unlock Requirements#Always Unlocked]]
 - [[Beat level|Unlock Requirements#Beat level & Par-ed level]]
 - [[Par-ed level|Unlock Requirements#Beat level & Par-ed level]]
 - [[Level group completion|Unlock Requirements#Level Group Completion]]
 - [[Bonus amount|Unlock Requirements#Bonus Amount]]
 - [[Custom|Unlock Requirements#Custom]]
 - [[Never|Unlock Requirements#Never]]

Not all unlock types use the parameters.

### Always Unlocked

Unlock type 0 is always unlocked. This means that the game doesn't check if it should be unlock,
it just always is.

This type doesn't need any parameters. Thus, it will always look something like this:

```
[0,"",""]
```

### Beat level & Par-ed level

Unlock type 1 is beat level and Unlock type 2 is par-ed level. The game will check if the specified level was beaten/par-ed.

These two unlocks have the same parameters, since they function similarly.

Parameter 1 is the name of the level group the level is located in.
It should be the full path to the group.

Parameter 2 is the name of the level.
**It should be the name of the level only** with no path to it and no suffix.

Examples:

```
[1,"res://Scenes/waterway/","Level_1-1"]
```

```
[2,"user://SRLevels/az/","1_1_0_Bonus_Level"]
```

### Level Group Completion

Unlock type 3 is level group completion. The game will lookup the specified group's completion percentage,
and if it higher or equal than the amount specified, it will unlock the unlock.

Parameter 1 is the name of the level group thats being checked.

Parameter 2 is the percentage completion from 0-100 without the decimal point, that the groups
completions percentage needs to pass.

Examples:

```
[3,"res://Scenes/waterway/",50]
```
*This is the unlock requirement used for Level_1--1*

### Bonus amount

Unlock type 4 is bonus amount. The game will lookup the specified group or groups bonus amount,
and if it higher or equal that the amount specified, it will unlock the unlock.

When looking for bonuses, the game will check every group that starts with parameter 1. This means
that you can write something like "res://" into parameter 1 and the game will check every group
whos path starts with "res://", and combines all of the bonus totals together.

Parameter 2 is the amount of bonuses required, and hasn't got a limited range. The combined bonus
amount of all the checked groups needs to be higher or equal this amount

Examples:

```
[4,"res://",6]
```
*This is the unlock requirement used for [[XT9|XT9]] in version 1*

### Custom

Unlock type 5 is custom. The game will look in the savefile for the specified value and check if
it says true or false.

Parameter 1 is the "pointer" to the value in the savefile. If prefix with a \*, it will search global values,
otherwise it will search the save values of the current group. Use the prefix with unlocks for characters
and level groups, since you don't want them tied to specific level groups.

Parameter 2 is unused.

Examples:

```
[5,"*character_missing",""]
```
*This is the unlock requirement used for [[missing|missing]]*

[[portals|Portal.tscn]], the [[finish|Finish.tscn]] or the [[unlock collectible|Collectible.tscn]] use the custom unlock "pointer" system to unlock unlocks.

### Never

Unlock type 6 is never. The unlock will never be unlocked.

This type doesn't need any parameters. Thus, it will always look something like this:

```
[6,"",""]
```

## Level Group Exceptions

All levels in [[level groups|Level Groups]] that aren't always unlocked get custom unlocks on top of
your specified unlocks. The values of these custom unlocks are local to groups, and are named
with the filename of the level they represent, without the suffix.

When the game is checking for level unlocks, it first checks these
custom unlocks to see if the level has been unlocked already, if it has, it skips the unlock
requirements set by you. This is so the game doesn't repeatedly check if you had unlocked
something when you already have it.

These custom unlocks also change how unlock type 6 functions. Instead of never unlocking,
it works just like custom unlocks do normaly, you just don't need to specify the value
thats being check yourself.

*When using [[portals|Portal.tscn]] or the [[finish|Finish.tscn]] to unlock a level, this is the prefered way to set it up,
since in the [[level group editor|Level Group Editor]] you just pick the last unlock option, and in the [[portal|Portal.tscn]]/[[finish|Finish.tscn]] you just type
the filename of the level with no suffix.*

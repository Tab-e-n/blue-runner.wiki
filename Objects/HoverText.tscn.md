
HoverText is an object for displaying text in levels.

### Game Information

Category | Info
:---: | :---:
Filepath | `res://Objects/Decor/HoverText.tscn`
Script | HoverText.gd
[Collision Type](https://github.com/Tab-e-n/blue-runner/wiki/List-of-Collision-Types) | *Area2D*
Can be placed in Editor? | Yes
[Object Type](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Normal
[Object Layer](https://github.com/Tab-e-n/blue-runner/wiki/Editor-Properties) | Selected

### Editable Properties

Property | Type
:---: | :---:
`scale` | Vector2
`z_index` | int
`order` | int
`text` | String
`font_path` | String
`offset` | Vector2
`text_size` | Vector2
`text_scale` | Vector2
`text_color` | Color
`follow_player` | bool
`delay_until_appearing` | int
`appear_time` | int

### [[Edit Mode|Level-Editor#Edit]] Interactions

HoverText has no edit mode interactions.

## Description

HoverText is usually invisible, only appearing when a player comes into range.
When in range it shows you text.

In the editor HoverText is comprised of a blue box, a dot and some text.
The dot shows the center of HoverText, the box indicates the bounding box
where the text appears, and the text is the text that appears.

## Usage

HoverText main strength lies in the fact that it can tell the player something you aren't
able to show them.

When a level starts, HoverText is invisible. It will remain invisible until a player comes
into it's bounding box, and then it will start to appear. __HoverText only detects players.__

When appearing, HoverText will slowly transform from fully transparent to opaque.
The amount of time it takes it to do that can be set with `appear_time`. Optionally,
HoverText can wait some time before starting this transformation, which can be set
with `delay_until_appearing`. Both of these properties are in frames, and SR runs at
60 frames per second.

To edit the text of HoverText change `text`. Show text can also either stay in one preset
point, or follow the player around if you set `follow_player` to true.

`text_size` defines the space that HoverText's text can occupy. Text will be written in one line
until a word would exceeds the defined box, in which case the word will start a new line. If their
isn't enough space defined bellow, the remaining text will not render fully.

You have a lot of control on how the shown text looks. With `text_scale` you can change the "font size" and
with `text_color` you can change the texts color. Changing `font_path` changes the font.
All fonts are located in `res://Text/` and should be suffixed with `.tres` in order to load them.
Here is every unique font or font variation you have access to, and their filepaths:

 - Lacrimae, `res://Text/Lacrimae.tres`
 - Lacrimae with an outline, `res://Text/Lacrimae_Outlined.tres`
 - Small Lacrimae, `res://Text/Lacrimae_Small.tres`
 - Medium sized Lacrimae, `res://Text/Lacrimae_Small_Spaced.tres`
 - ModernDOS, `res://Text/ModernDOS.tres`
 - Shixel, `res://Text/Shixel.tres`
 - Massive Shixel, `res://Text/Shixel_Big.tres`
 - Shixel with an outline, `res://Text/Shixel_Outlined.tres`
 - Small Shixel, `res://Text/Shixel_Small.tres`

## Trivia

## Pictures

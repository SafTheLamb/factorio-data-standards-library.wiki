# class fds_icon











---

## methods
---

### fds_icon.is_left_alignment
---
```lua
function fds_icon.is_left_alignment(alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
}) ->  boolean
```












### fds_icon.is_center_alignment
---
```lua
function fds_icon.is_center_alignment(alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
}) ->  boolean
```












### fds_icon.is_right_alignment
---
```lua
function fds_icon.is_right_alignment(alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
}) ->  boolean
```












### fds_icon.is_top_alignment
---
```lua
function fds_icon.is_top_alignment(alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
}) ->  boolean
```












### fds_icon.is_middle_alignment
---
```lua
function fds_icon.is_middle_alignment(alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
}) ->  boolean
```












### fds_icon.is_bottom_alignment
---
```lua
function fds_icon.is_bottom_alignment(alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
}) ->  boolean
```












### fds_icon.adjust_icon
---
```lua
function fds_icon.adjust_icon(
  icon: (data.IconData|data.IconData[]),
  in_scale: double,
  in_shift: data.Vector
) ->  (data.IconData|data.IconData[])
```





Moves and scales an icon / icons. Careful: will modify the passed in icon(s).








### fds_icon.make_corner_icon
---
```lua
function fds_icon.make_corner_icon(
  prototype_type: string?,
  prototype_name: string,
  alignment: fds_icon.alignment {
    top_left = "top-left",
    middle_left = "middle-left",
    bottom_left = "bottom-left",
    top_center = "top-center",
    middle_center = "middle-center",
    bottom_center = "bottom-center",
    top_right = "top-right",
    middle_right = "middle-right",
    bottom_right = "bottom-right",
},
  scale: double?,
  shift_amount: double?
)
 ->  data.IconData
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?
 ->  data.IconData?

```
@param `prototype_type` - Type of the prototype to get the icon from, or nil to use an image file directly.

@param `prototype_name` - Name of the prototype to get the icon from, or the mod-relative filepath.

@param `alignment` - Which "corner" to put the sub-icon in.

@param `scale` - How much to shrink the corner icon. Defaults to 0.5.

@param `shift_amount` - Overrides the auto-calculated shift amount.






Constructs an icon for the given prototype, if it exists. Supports prototypes with multiple icons.
This returns an unpacked list of icons, so you can use this within the icons={} definition.
**Example:**
```
recipe.icons = {
    {icon="__my-mod__/graphics/icons/red-circle.png"},
    fds_icon.make_corner_icon("item", "blue-circle", fds_icon.alignment.top_left)
}
```








### fds_icon.make_big_corner_icon
---
```lua
function fds_icon.make_big_corner_icon(
  prototype_type: any,
  prototype_name: any
) ->  data.IconData
```





Shortcut for making icon with shift -12 and scale 0.4








### fds_icon.convert_to_icons
---
```lua
function fds_icon.convert_to_icons(prototype: table) -> success boolean
```

@return `success` - Whether the prototype now has an icons table





Converts the provided prototype to have icons, instead of icon and icon_size








### fds_icon.adjust_to_fit
---
```lua
function fds_icon.adjust_to_fit(icons: data.IconData[]) ->  (data.IconData|data.IconData[])
```





Adjusts icons to fit within the [-16, 16] bounds that icons are usually contained within.








### fds_icon.add_big_corner_icon
---
```lua
function fds_icon.add_big_corner_icon(
  prototype_or_icons: (table|data.IconData[]),
  source_type: string,
  source_name: string
) ->  boolean
```
@param `prototype_or_icons` - Target prototype or icons to add to

@param `source_type` - Type of the prototype to get the corner icons from

@param `source_name` - Name of the prototype to get the corner icons from






Shortcut for adding a big corner icon BEHIND the target's existing icon








### fds_icon.to_layers
---
```lua
function fds_icon.to_layers(icons: data.IconData[]) -> sprites data.Sprite[]
```
@param `icons` - Icons to convert


@return `sprites` - New sprite layers





Converts icons to sprites.
e.g: `layers = fds_icon.to_layers(data.raw.recipe["scrap-recycling"].icons)`











## fields
---

### fds_icon.alignment
---
```lua
fds_icon.alignment : fds_icon.alignment {
    top_left: string = "top-left",
    middle_left: string = "middle-left",
    bottom_left: string = "bottom-left",
    top_center: string = "top-center",
    middle_center: string = "middle-center",
    bottom_center: string = "bottom-center",
    top_right: string = "top-right",
    middle_right: string = "middle-right",
    bottom_right: string = "bottom-right",
}
```












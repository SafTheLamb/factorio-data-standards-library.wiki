# global lib.shared








---

## methods
---

### M.find_recipe
---
```lua
function M.find_recipe(
  recipe_in: (string|data.RecipePrototype)?,
  required: any
)
 ->  data.RecipePrototype?
 ->  string?

```





Gets the given recipe if it exists, either by name (e.g. "iron-gear-wheel"), or the literal recipe prototype itself.
This may seem odd, but this allows many functions to accept either a recipe name, or modify a recipe that hasn't been added to data.raw.recipes








### M.are_surface_conditions_compatible
---
```lua
function M.are_surface_conditions_compatible(
  surface_conditions: SurfaceCondition[]?,
  surface_properties: table<SurfacePropertyID,double>?
) -> are_compatible boolean
```





Checks if a set of surface conditions are met by a set of surface properties
If there's a condition for a property that is not contained within the properties table, the default value for that surface property will be checked








### M.make_surface_conditions_compatible
---
```lua
function M.make_surface_conditions_compatible(
  surface_conditions: SurfaceCondition[]?,
  surface_properties: table<SurfacePropertyID,double>?
) ->  nil
```
@param `surface_conditions` - Conditions to relax






Relaxes the limits of all surface conditions to be permitted by a set of surface properties








### M.get_surface_condition
---
```lua
function M.get_surface_condition(
  prototype,
  property_name
) ->  any
```












### M.set_surface_condition
---
```lua
function M.set_surface_condition(
  prototype,
  new_condition
) ->  nil
```












### M.remove_surface_condition
---
```lua
function M.remove_surface_condition(
  prototype,
  property_name
) ->  boolean
```
















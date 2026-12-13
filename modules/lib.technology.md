# global lib.technology








---

## methods
---

### M.find
---
```lua
function M.find(
  tech_in: (string|data.TechnologyPrototype),
  required: boolean?
)
 -> technology data.TechnologyPrototype?
 -> tech_name string?

```
@param `tech_in` - Name of the tech to search for, or the technology itself.

@param `required` - If this is true, an error will be thrown if the tech doesn't exist.


@return `tech_name` - Optionally get the tech_name back, for legacy purposes.












### M.find_by_unlock
---
```lua
function M.find_by_unlock(
  recipe_name: string,
  required: boolean?
) -> technologies data.TechnologyPrototype[]
```
@param `required` - If this is true, an error will be thrown if no matching technologies are found.






Finds all technologies with the given recipe unlock.








### M.find_by_prereq
---
```lua
function M.find_by_prereq(
  prereq_name: string,
  required: boolean?
) -> technologies data.TechnologyPrototype[]
```
@param `required` - If true, an error will be thrown if no matching technologies are found.






Finds all technologies with the given prerequisite tech.








### M.merge_technology
---
```lua
function M.merge_technology(
  target_tech_in: (string|data.TechnologyPrototype),
  merge_tech_in: (string|data.TechnologyPrototype),
  remove_merged_tech: boolean?
) ->  nil
```
@param `merge_tech_in` - Technology that receives all effects from the first technology

@param `remove_merged_tech` - Default true






Merges all effects from one technology into another technology, and optionally removes the original tech by hiding it and severing all connections.
The target technology will inherit all prerequisites and effects from the merged technology.
All technologies that had the merged technology as a prerequisite will be updated as well.








### M.remove_technology
---
```lua
function M.remove_technology(tech_in: (string|data.TechnologyPrototype)) ->  nil
```





Removes all references to the given tech








### M.has_prereq
---
```lua
function M.has_prereq(
  tech_in,
  prereq_name
) ->  boolean
```












### M.has_prereq_recursive
---
```lua
function M.has_prereq_recursive(
  tech_in,
  prereq_name
) ->  boolean
```












### M.has_any_prereq_recursive
---
```lua
function M.has_any_prereq_recursive(
  tech_in,
  prereq_map
) ->  boolean
```












### M.add_prereq
---
```lua
function M.add_prereq(
  tech_in,
  prereq_in
) ->  unknown?
```












### M.replace_prereq
---
```lua
function M.replace_prereq(
  tech_in,
  old_prereq_in,
  new_prereq_in
) ->  boolean
```












### M.remove_prereq
---
```lua
function M.remove_prereq(
  tech_in,
  prereq_in
) ->  boolean
```












### M.add_effect
---
```lua
function M.add_effect(
  tech_in,
  effect,
  index
) -> True boolean
```

@return `True` - if the technology exists












### M.add_unlock
---
```lua
function M.add_unlock(
  tech_in,
  recipe_in,
  index
) -> True boolean
```

@return `True` - if the unlock was added OR was already present












### M.check_recipe_unlocks
---
```lua
function M.check_recipe_unlocks(recipe_in) ->  nil
```












### M.replace_unlock
---
```lua
function M.replace_unlock(
  tech_in,
  old_recipe_name,
  new_recipe_name
) ->  boolean
```












### M.remove_unlock
---
```lua
function M.remove_unlock(
  tech_in,
  recipe_name
) ->  boolean
```












### M.move_effects
---
```lua
function M.move_effects(
  old_tech_in: string,
  new_tech_in: string
) -> True boolean
```
@param `old_tech_in` - OR TechnologyPrototype: Technology to move effects from.

@param `new_tech_in` - OR TechnologyPrototype: Technology to move effects to.


@return `True` - if both technologies exist, even if no effects were moved.





Moves all technology effects from the old technology to the new technology if both exist.








### M.reorder_unlocks
---
```lua
function M.reorder_unlocks(
  tech_in: string,
  recipe_order: table
) -> True boolean
```
@param `tech_in` - OR TechnologyPrototype

@param `recipe_order` - : List of recipe names in desired order. Unlisted effects will be moved to the end, perserving their current order.


@return `True` - if any unlocks were reordered.












### M.add_cost_ingredient
---
```lua
function M.add_cost_ingredient(
  tech_in,
  pack_name
) ->  nil
```












### M.modify_cost
---
```lua
function M.modify_cost(
  tech_in,
  modifiers
) ->  nil
```












### M.scale_cost
---
```lua
function M.scale_cost(
  tech_in,
  scalars
) ->  nil
```












### M.remove_cost_ingredient
---
```lua
function M.remove_cost_ingredient(
  tech_in,
  pack_name
) ->  nil
```












### M.set_research_craft_item
---
```lua
function M.set_research_craft_item(
  tech_in,
  item_name,
  amount
) ->  nil
```












### M.set_research_craft_fluid
---
```lua
function M.set_research_craft_fluid(
  tech_in,
  fluid_name,
  amount
) ->  nil
```
















# global lib.entity








---

## methods
---

### M.get_resistances
---
```lua
function M.get_resistances(
  entity_type,
  entity_name
) ->  nil
```












### M.get_resistance
---
```lua
function M.get_resistance(
  entity_type: string,
  entity_name: string,
  damage_type: string
) ->  data.Resistance
```





Gets the resistance a given prototype has.








### M.set_resistance
---
```lua
function M.set_resistance(
  entity_type,
  entity_name,
  new_resistance
) ->  nil
```





Sets the damage resistance for a given prototype.








### M.add_resistance
---
```lua
function M.add_resistance(
  entity_type,
  entity_name,
  add_resistance
) ->  nil
```












### M.remove_resistance
---
```lua
function M.remove_resistance(
  entity_type,
  entity_name,
  damage_type
) ->  nil
```












### M.get_surface_condition
---
```lua
function M.get_surface_condition(
  entity_type,
  entity_name,
  property_name
) ->  any
```












### M.set_surface_condition
---
```lua
function M.set_surface_condition(
  entity_type,
  entity_name,
  new_property
) ->  nil
```












### M.remove_surface_condition
---
```lua
function M.remove_surface_condition(
  entity_type,
  entity_name,
  property_name
) ->  any
```
















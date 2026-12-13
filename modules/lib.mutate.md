# global lib.mutate








---

## methods
---

### M.can_mutation_run
---
```lua
function M.can_mutation_run(mutation) ->  boolean
```





Gets whether the mutation is enabled based on its conditions, if it has any
mutation.settings (FdsSettingCondition)








### M.mutate
---
```lua
function M.mutate(
  mutations,
  callback
) ->  nil
```





Executes all mutations passed in using the given callback if their conditions are met
mutations (FdsMutationInfo structs, see below): Data about each mutation and conditions about when to run it












# class fds_recipe











---

## methods
---

### fds_recipe.find_by_ingredient
---
```lua
function fds_recipe.find_by_ingredient(ingredient_name: string) -> recipes table
```
@param `ingredient_name` - Name of the ingredient to search for.


@return `recipes` - All matching recipes.





Gets all recipes that have the given ingredient.








### fds_recipe.find_by_category
---
```lua
function fds_recipe.find_by_category(category_name: string) -> recipes data.RecipePrototype[]
```
@param `category_name` - Name of the category to search for.


@return `recipes` - All recipes with the given category.





Returns all recipes that have the given crafting category.








### fds_recipe.find_by_result
---
```lua
function fds_recipe.find_by_result(result_name: string) -> recipes data.RecipePrototype[]
```
@param `result_name` - Name of the result to search for.


@return `recipes` - All recipes with the given result.





Returns all recipes that have the given result.








### fds_recipe.has_category
---
```lua
function fds_recipe.has_category(
  recipe_in: (string|data.RecipePrototype),
  category_name: string
) -> has_category boolean
```
@param `recipe_in` - The recipe to check.

@param `category_name` - Name of the category to search for.


@return `has_category` - Returns true if the recipe has the given crafting category.





Checks whether the recipe has the given crafting category.








### fds_recipe.has_any_category
---
```lua
function fds_recipe.has_any_category(
  recipe_in: (string|data.RecipePrototype),
  category_map: table
) -> any_contained boolean
```
@param `recipe_in` - The recipe to check.

@param `category_map` - A table with ["category-name"] = true. A list can be converted to a map with util.list_to_map from __core__.lualib.util


@return `any_contained` - Returns true if the recipe has any of the given crafting categories.





Checks whether the recipe has any of the given crafting categories.








### fds_recipe.add_category
---
```lua
function fds_recipe.add_category(
  recipe_in: (string|data.RecipePrototype),
  category_name: string
) -> categories string[]?
```
@param `recipe_in` - The recpie to modify.

@param `category_name` - Name of the category to add.


@return `categories` - New list of categories for the recipe.





Adds the given crafting category to the recipe, if it doesn't already have it.








### fds_recipe.remove_category
---
```lua
function fds_recipe.remove_category(
  recipe_in: (string|data.RecipePrototype),
  category_name: string,
  allow_empty: boolean?
) -> was_removed boolean
```
@param `recipe_in` - The recipe to modify.

@param `category_name` - Name of the category to remove.

@param `allow_empty` - If true, will allow the categories table to be {}, which is normally invalid.


@return `was_removed` - Returns true if the recipe





Removes the given crafting category from the recipe.
Since {} is an invalid entry for data.RecipePrototype.categories, the default behavior is setting the categories to nil.
This implicitly means that the recipe is added to the default "crafting" crafting category.
Either use allow_empty to let it become {}, or add categories first before removing to avoid this scenario.








### fds_recipe.replace_category
---
```lua
function fds_recipe.replace_category(
  recipe_in: (string|data.RecipePrototype),
  old_category: string,
  new_category: string
) -> was_replaced boolean
```
@param `recipe_in` - The recipe to modify.

@param `old_category` - The category to replace.

@param `new_category` - The new category to give the recipe.


@return `was_replaced` - Returns true if the replace was new category was successfully applied.





Replaces the given crafting category for the recipe with another category.
Will NOT add new_category if old_category was not present.
If new_category already exists, old_category will be removed








### fds_recipe.set_categories
---
```lua
function fds_recipe.set_categories(
  recipe_in: (string|data.RecipePrototype),
  categories: string[]
) ->  nil
```
@param `recipe_in` - The recipe to modify.






Prefer to use the above, such as replace_category("recipe", "crafting", "hand-crafting"). This is very prone to causing compatibility issues.








### fds_recipe.get_time
---
```lua
function fds_recipe.get_time(recipe_in: (string|data.RecipePrototype)) -> energy_required number?
```
@param `recipe_in` - The recipe to check.


@return `energy_required` - The crafting time, if the recipe exists.





Gets how long it takes to craft a recipe by default.








### fds_recipe.scale_time
---
```lua
function fds_recipe.scale_time(
  recipe_in: (string|data.RecipePrototype),
  time_scalar: number
) -> energy_required number?
```
@param `recipe_in` - The recipe to modify.

@param `time_scalar` - How much to multiply the energy_required by. Must be positive


@return `energy_required` - The new crafting time.





Multiplies the crafting time of the given recipe.








### fds_recipe.add_time
---
```lua
function fds_recipe.add_time(
  recipe_in: (string|data.RecipePrototype),
  time_to_add: number
) -> energy_required number?
```
@param `recipe_in` - The recipe to modify.

@param `time_to_add` - Amount to increase the crafting time.


@return `energy_required` - The new crafting time.





Increases the crafting time of the given recipe.








### fds_recipe.set_time
---
```lua
function fds_recipe.set_time(
  recipe_in: (string|data.RecipePrototype),
  new_time: number
) ->  nil
```
@param `recipe_in` - The recipe to modify.

@param `new_time` - Amount to set the crafting time to.






Override the crafting time of the given recipe.








### fds_recipe.get_ingredient
---
```lua
function fds_recipe.get_ingredient(
  recipe_in: (string|data.RecipePrototype),
  ingredient_name: (data.ItemName|data.FluidName)
)
 -> index integer?
 -> ingredient data.IngredientPrototype?

```
@param `recipe_in` - Name of the recipe (eg "iron-gear-wheel") or the recipe itself.

@param `ingredient_name` - Name of ingredient to find.


@return `index` - Index in the ingredient list, if it exists.

@return `ingredient` - The ingredient prototype, if it exists.





Gets the ingredient from the recipe, if it exists.








### fds_recipe.add_ingredient
---
```lua
function fds_recipe.add_ingredient(
  recipe_in: (string|data.RecipePrototype),
  new_ingredient: (data.ItemIngredientPrototype|data.FluidIngredientPrototype),
  allow_combine: boolean?,
  index: integer?
) -> success boolean
```
@param `recipe_in` - The recipe to modify.

@param `new_ingredient` - The ingredient to add, as a prototype.

@param `allow_combine` - Unless explicitly set to false, the new ingredient will be combined with existing ingredients.

@param `index` - Index to insert the ingredient. Adds to the end if not specified.






Adds an ingredient to a recipe. Specify the ingredient in its standard format.
If the ingredient already exists, 

**Example:**
```lua
local frep = require("__fdsl__.lib.recipe")
frep.add_ingredient("assembling-machine-3", {type="fluid", name="lubricant", amount=10}) -- Adds 10 lubricant
frep.add_ingredient("assembling-machine-3", {type="item", name="speed-module", amount=1}) -- Increases speed module cost from 4 to 5
```








### fds_recipe.modify_ingredient
---
```lua
function fds_recipe.modify_ingredient(
  recipe_in: (string|data.RecipePrototype),
  ingredient_name: string,
  modifiers: table
) ->  nil
```
@param `recipe_in` - The recipe to modify.

@param `ingredient_name` - Name of the ingredient to modify.

@param `modifiers` - List of properties to override, e.g: `{amount=1}`






Change the properties of a recipe's ingredient.
Will work on properties that were previously missing.

**Example:**
```lua
local frep = require("__fdsl__.lib.recipe")
frep.modify_ingredient("steel-plate", "iron-plate", {amount=20}) -- Changes iron plate cost to 20
frep.modify_ingredient("heavy-oil-cracking", "heavy-oil", {minimum_temperature = 100}) -- Sets minimum temperature to 100
```








### fds_recipe.scale_ingredient
---
```lua
function fds_recipe.scale_ingredient(
  recipe_in: any,
  ingredient_name: any,
  scalars: any
) ->  nil
```





Scales the properties of a recipe's ingredient.
Does nothing if the property is not already defined.

**Example:**
```lua
local frep = require("__fdsl__.lib.recipe")
frep.scale_ingredient("electronic-circuit", "copper-cable", {amount=2}) -- Changes copper cable cost from 3 to 6
frep.scale_ingredient("light-oil-cracking", "light-oil", {minimum_temperature=0.5}) -- Does nothing
```








### fds_recipe.scale_ingredients
---
```lua
function fds_recipe.scale_ingredients(
  recipe_in,
  scalars
) ->  nil
```












### fds_recipe.replace_ingredient
---
```lua
function fds_recipe.replace_ingredient(
  recipe_in: (string|data.RecipePrototype),
  old_ingredient_name: string,
  new_ingredient: (string|data.IngredientPrototype),
  no_combine: boolean?
) -> success boolean
```
@param `recipe_in` - The recipe to modify.

@param `old_ingredient_name` - Name of the old ingredient to replace.

@param `new_ingredient` - Either the name of the new ingredient, or an entirely new ingredient definition. e.g: `"iron-plate"` or `{type="item", name="copper-plate", amount=1}`

@param `no_combine` - If true, then will do nothing if the new ingredient already exists.






Replaces the existing ingredient for a recipe with a new one. Does nothing if the old ingredient does not exist.
If you want the new ingredient to still be added if the old ingredient does not exist, call `remove_ingredient` followed by `add_ingredient`.








### fds_recipe.split_ingredient
---
```lua
function fds_recipe.split_ingredient(
  recipe_in: (string|data.RecipePrototype),
  old_ingredient_name: string,
  new_ingredients: (string[]|table<string,number>),
  no_combine: boolean?
) ->  nil
```
@param `recipe_in` - The recipe to modify.

@param `old_ingredient_name` - Name of the ingredient to split.

@param `new_ingredients` - List of new ingredients, optionally with split amount. The old ingredient CAN be included. e.g. `{["iron-plate"]=0.5, ["copper-plate"]=0.5}`.
Split amount is not a weight, but instead a scale on the ingredient amount.






Splits the old ingredient into the new set of ingredients.








### fds_recipe.remove_ingredient
---
```lua
function fds_recipe.remove_ingredient(
  recipe_in: (string|data.RecipePrototype),
  ingredient_name: string
) -> success boolean
```
@param `recipe_in` - The recipe to modify.

@param `ingredient_name` - Name of the ingredient to remove.


@return `success` - Returns true if the ingredieent was found and removed.





Removes the provided ingredient from the given recipe.








### fds_recipe.get_result
---
```lua
function fds_recipe.get_result(
  recipe_in: (string|data.RecipePrototype)?,
  result_id: (string|integer)
)
 -> result_index integer?
 -> result_prototype (data.FluidProductPrototype|data.ItemProductPrototype)?

```
@param `recipe_in` - The recipe or name of the recipe to search.

@param `result_id` - Name or index of the result to find.


@return `result_index` - Index of the result in recipe.results.

@return `result_prototype` - The result prototype, if it exists.





Gets the requested recipe result, if it exists.
NOTE: The result is returned in `name,object` format.

**Examples:**
```lua
local frep = require("__fdsl__.lib.recipe")
local result_name,result = frep.get_result("advanced-oil-processing", "light-oil")
log(serpent.block(result))
```








### fds_recipe.add_result
---
```lua
function fds_recipe.add_result(
  recipe_in: (string|data.RecipePrototype),
  new_result: (string|data.ItemProductPrototype|data.FluidProductPrototype),
  allow_combine: boolean?,
  new_index: integer?
) ->  (table|boolean)
```
@param `recipe_in` - Recipe to modify.

@param `allow_combine` - If false, will assert if a conflicting result exists.






Adds the provided result to the given recipe.
recipe_in (RecipeID string OR table): Name of the recipe, (eg "iron-gear-wheel") or the recipe itself. Nothing happens if the recipe is not defined. Will assert if FDS_ASSERT is true.
new_result (ResultPrototype table): ResultPrototype to add.
allow_combine (optional, boolean): If false, will assert if a conflicting result exists.
new_index (optional, int): If set and new_result is unique, inserts the result at this index.
Adds the provided result to the given recipe.








### fds_recipe.modify_result
---
```lua
function fds_recipe.modify_result(
  recipe,
  result_name: string,
  modifiers: any
) ->  (data.FluidProductPrototype|data.ItemProductPrototype)?
```





Changes a set of properties on the given result of a recipe.
recipe_in (RecipeID string OR table): Name of the recipe or the recipe itself.
result_name (ItemID or FluidID string): Name of the result.
modifiers (dictionary of ProductPrototype values): Map of values to change. e.g. {amount=0, amount_min=0, amount_max=10}
Changes a set of properties on the given result of a recipe.








### fds_recipe.scale_result
---
```lua
function fds_recipe.scale_result(
  recipe_in: (string|data.RecipePrototype)?,
  result_name: string,
  scalars: (number|table<string,number>)
) ->  (data.FluidProductPrototype|data.ItemProductPrototype)?
```





Scales the set of properties on the given result of a recipe.








### fds_recipe.replace_result
---
```lua
function fds_recipe.replace_result(
  recipe: (string|data.RecipePrototype)?,
  old_result_name: string,
  new_result: (string|data.ItemProductPrototype|data.FluidProductPrototype),
  no_combine: boolean?
) ->  data.ProductPrototype?
```
@param `old_result_name` - Name of result to replace (eg "iron-plate")

@param `new_result` - Result to replace with. If an ResultPrototype is provided, replaces the whole thing. If a string, changes the result name.

@param `no_combine` - If true, will abort if an existing result conflicts with new_result.






Replaces the given result of a recipe with a new result.
You can either replace the item without modifying the other properties, or specify an entirely new result definition.

**Example:**
```
local frep = require("__fdsl__.lib.recipe")
frep.replace_result("advanced-oil-processing", "petroleum-gas", "steam")
frep.replace_result("kovarex-enrichment-process", "uranium-235", {type="item", name="fish", amount=100})
```








### fds_recipe.reorder_result
---
```lua
function fds_recipe.reorder_result(
  recipe: (data.RecipePrototype|string)?,
  result_name: string,
  new_index: integer
) ->  boolean
```
@param `recipe` - The recipe to modify.

@param `result_name` - The result to reorder.

@param `new_index` - The new index, clamped to [1,#recipe.results].






Change the order of the provided result from the given recipe.








### fds_recipe.remove_result
---
```lua
function fds_recipe.remove_result(
  recipe_in: string,
  result_name: string
) ->  boolean
```
@param `recipe_in` - Name of the recipe (eg "iron-gear-wheel"). Nothing happens if the recipe is not defined. Will assert if FDS_ASSERT is true.

@param `result_name` - Name of the result to remove.






Removes the provided result from the given recipe.








### fds_recipe.get_unused_shared_probability
---
```lua
function fds_recipe.get_unused_shared_probability(recipe_in: (table|string)) -> unused_ranges table?
```
@param `recipe_in` - Name of the recipe, or the RecipePrototype itself.


@return `unused_ranges` - Ranges that are free for other results to be added to.





Gets all shared probability ranges that do not yield any results.








### fds_recipe.optimize_shared_probability
---
```lua
function fds_recipe.optimize_shared_probability(
  recipe_in: (table|string),
  in_unused_ranges: table?
) ->  nil
```
@param `recipe_in` - The recipe to defragment, if it has shared probabilities.

@param `in_unused_ranges` - Pre-calculated unused ranges (from get_unused_shared_probability).






Defragment the shared probability ranges to increase the amount of contiguous probability space.
Biases everything to start at 0, and will not break any overlaps of shared probability ranges between results.








### fds_recipe.add_shared_probability_result
---
```lua
function fds_recipe.add_shared_probability_result(
  recipe_in: (data.RecipeName|data.RecipePrototype),
  result_to_add: data.ProductPrototype,
  probability: number,
  allow_optimizing: boolean?,
  index: integer?
) -> shared_probability table?
```
@param `recipe_in` - The recipe to modify.

@param `result_to_add` - The result prototype to add, excluding the shared_probability.

@param `probability` - The size of the probability range for the new result (max - min).

@param `allow_optimizing` - (default=true) Auto-optimize probabilities if the result CAN be added, but the range is too fragmented.

@param `index` - Index within results to insert the new ingredient.


@return `shared_probability` - The shared probability range of the recipe added, if successful.





Add a shared probability result with the given total probability.
Best practice is to remove unwanted results with shared probability before adding new ones.








### fds_recipe.add_result_probability
---
```lua
function fds_recipe.add_result_probability(
  recipe_in: (data.RecipeName|data.RecipePrototype),
  result_id: (string|integer),
  probability_to_add: number
) -> new_probability number?
```
@param `recipe_in` - Name of the recipe to modify.

@param `result_id` - Name or index of the result to modify.

@param `probability_to_add` - Amount to increase probability (or decrease if negative).


@return `new_probability` - Probability of the result, if it existed.





Add or subtract probability from the given result. Results with 0 probability are removed.








### fds_recipe.get_surface_condition
---
```lua
function fds_recipe.get_surface_condition(
  recipe_in: any,
  property_name: any
) ->  unknown?
```





comment








### fds_recipe.set_surface_condition
---
```lua
function fds_recipe.set_surface_condition(
  recipe_in,
  new_property
) ->  nil
```












### fds_recipe.remove_surface_condition
---
```lua
function fds_recipe.remove_surface_condition(
  recipe_in,
  property_name
) ->  any
```















## fields
---

### fds_recipe.find
---
```lua
fds_recipe.find : any
```












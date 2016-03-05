`minetweaker.recipes.IRecipeManager`  
  
The IRecipeManager instance is available throug the recipes global variable.  
The RecipeManager adds and removes crafting recipes.  
  
## Methods

####.remove(IIngredient output)
> `as int`  
> @param *output* recipe output pattern  
> @return number of removed recipes  
  
Removes all crafting recipes crafting the specified item.  
  

####.removeShaped(IIngredient output, @Optional IIngredient[][] ingredients)
> `as int`  
> @param *output* recipe output  
> @param *ingredients* recipe ingredients  
> @return number of removed recipes  
  
Removes shaped recipes.  
  

####.removeShapeless(IIngredient output, @Optional IIngredient[] ingredients, @Optional boolean wildcard)
> `as int`  
> @param *output* recipe output  
> @param *ingredients* recipe ingredients  
> @param *wildcard* if the recipe may contain other ingredients too, besides the ones specified  
> @return number of removed recipes  
  
Removes shapeless recipes.  
  
  
####.addShaped(IItemStack output, IIngredient[][] ingredients, @Optional IRecipeFunction function)
> `void`  
> @param *output* recipe output  
> @param *ingredients* recipe ingredients  
> @param *function* recipe function (optional)  
  
Adds a shaped recipe.  
  

####.addShapedMirrored(IItemStack output, IIngredient[][] ingredients, @Optional IRecipeFunction function)
> `void`  
> @param *output* recipe output  
> @param *ingredients* recipe ingredients  
> @param *function* recipe function (optional)  
  
Adds a mirrored shaped recipe.  
  
  
####.addShapeless(IItemStack output, IIngredient[][] ingredients, @Optional IRecipeFunction function)
> `void`  
> @param *output* recipe output  
> @param *ingredients* recipe ingredients  
> @param *function* recipe function (optional)  
  
Adds a shapeless recipe.  
  

####.craft(IItemStack[][] contents)
> `as IItemStack`  
> @param *contents* crafting inventory contents  
> @return crafting result, or null  
  
Performs a crafting with the specified ingredients. Returns null if no crafting recipe exists.  
  
  
####.getRecipesFor(IIngredient ingredient)
> `as List<ICraftingRecipe>`  
> @param *ingredient* ingredient to find  
> @return crafting recipes for the given item(s)  
  
Returns all crafting recipes resulting in the given ingredient.  
  

## Properties  
  
####.all
> `as List<ICraftingRecipe>`  
> @return all crafting recipes  
  
Returns all crafting recipes.  
  
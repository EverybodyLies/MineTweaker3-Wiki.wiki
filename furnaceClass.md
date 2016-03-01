`minetweaker.recipes.IFurnaceManager`

	@ZenMethod
	public void remove(IIngredient output, @Optional IIngredient input);

	@ZenMethod
	public void addRecipe(IItemStack output, IIngredient input, @Optional double xp);

	@ZenMethod
	public void setFuel(IIngredient item, int fuel);

	@ZenMethod
	public int getFuel(IItemStack item);
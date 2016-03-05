`minetweaker.game.IGame`  
  
Game interface. Used to obtain general game information.

## Properties

####.items
> `as List<IItemDefinition>`  
> @return game items  
  
Retrieves the item definitions in this game.  


####.blocks
> `as List<IBlockDefinition>`  
> @return block definitions
  
Retrieves the blocks definitions in this game.  


####.liquids
> `as List<ILiquidDefinition>`  
> @return game liquids
  
Retrieves the liquids in this game.  


####.entities
> `as List<IEntityDefinition>`  
> @return game entities
  
Retrieves the entities in this game.  


####.biomes
> `as List<IBiome>`  
> @return game biomes
  
Retrieves the biomes in this game.  


## Methods

####.setLocalization(String key, String value)
> `void`  
> @param *key* localization key  
> @param *value* localization value
  
Sets a localization value.  


####.setLocalization(String lang, String key, String value)
> `void`  
> @param *lang* language  
> @param *key* localization key  
> @param *value* localization value
  
Sets a localization value.  
  

####.localize(String key)
> `as String`  
> @param *key* localization key  
> @return localized value
  
Gets a localized string.  


####.localize(String key, String lang)
> `as String`  
> @param *key* localization key  
> @param *lang* language  
> @return localized value 
  
Gets a localized string.  

___

`game.lock();`  
`game.isLocked();` return `boolean`  
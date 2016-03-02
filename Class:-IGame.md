`minetweaker.game.IGame`  
  
Game interface. Used to obtain general game information.

## Properties

####**.items**  
> `List<IItemDefinition>`  
> @return game items
  
Retrieves the item definitions in this game.  


####**.blocks**  
> `List<IBlockDefinition>`  
> @return block definitions
  
Retrieves the blocks definitions in this game.  


####**.liquids**  
> `List<ILiquidDefinition>`  
> @return game liquids
  
Retrieves the liquids in this game.  


####**.entities**  
> `List<IEntityDefinition>`  
> @return game entities
  
Retrieves the entities in this game.  


####**.biomes**  
> `List<IBiome>`  
> @return game biomes
  
Retrieves the biomes in this game.  


## Methods

####**.setLocalization(String key, String value);**  
> `void`  
> @param key localization key  
> @param value localization value
  
Retrieves the item definitions in this game.  
  
  
`game.setLocalization(String key, String value);`  
`game.setLocalization(String lang, String key, String value);`  
`game.localize(String key);` return `String`  
`game.localize(String key, String lang);` return `String`  
  
`game.lock();`  
`game.isLocked();` return `boolean`  
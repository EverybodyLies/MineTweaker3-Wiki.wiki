`minetweaker.game.IGame`  
  
Game interface. Used to obtain general game information.

##**.items**  
> `return List<IItemDefinition>`
  
Retrieves the item definitions in this game.  
Return game items.  
  
  
##**.blocks**  
> `return List<IBlockDefinition>`
  
Retrieves the blocks definitions in this game.  
Return block definitions.  
  
  
##**.liquids**  
> `return List<ILiquidDefinition>`
  
Retrieves the liquids in this game.  
Return game liquids.  
  
  
##**.entities**  
> `return List<IEntityDefinition>`
  
Retrieves the entities in this game.  
Return game entities.  
  
  
##**.entities**  
> `return List<IEntityDefinition>`
  
Retrieves the entities in this game.  
Return game entities.  
  
  
##**.entities**  
> `return List<IBiome>`
  
Retrieves the biomes in this game.  
Return game biomes.  
  
  

  
`game.setLocalization(String key, String value);`  
`game.setLocalization(String lang, String key, String value);`  
`game.localize(String key);` return `String`  
`game.localize(String key, String lang);` return `String`  
  
`game.lock();`  
`game.isLocked();` return `boolean`  
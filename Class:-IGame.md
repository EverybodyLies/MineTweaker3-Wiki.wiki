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



`game.blocks` return `List<IBlockDefinition>`  
`game.liquids` return `List<ILiquidDefinition>`  
`game.entities` return `List<IEntityDefinition>`  
`game.biomes` return  `List<IBiome>`  
  
`game.setLocalization(String key, String value);`  
`game.setLocalization(String lang, String key, String value);`  
`game.localize(String key);` return `String`  
`game.localize(String key, String lang);` return `String`  
  
`game.lock();`  
`game.isLocked();` return `boolean`  
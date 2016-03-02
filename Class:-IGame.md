`minetweaker.game.IGame`  
  
Game interface. Used to obtain general game information.
  
`game.items` return `List<IItemDefinition>`  
`game.blocks` return `List<IBlockDefinition>`  
`game.liquids` return `List<ILiquidDefinition>`  
`game.biomes` return  `List<IBiome>`  
`game.entities` return `List<IEntityDefinition>`  
  
`game.setLocalization(String key, String value);`  
`game.setLocalization(String lang, String key, String value);`  
`game.localize(String key);` return `String`  
`game.localize(String key, String lang);` return `String`  
  
`game.lock();`  
`game.isLocked();` return `boolean`  

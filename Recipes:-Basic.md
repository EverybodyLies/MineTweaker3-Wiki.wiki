Бла-бла. Таки рецепты, таки можно работать, таки вот вам базовые варианты:

#### Удаление рецептов

Bla-bla:

    recipes.remove(<minecraft:glowstone>);

Bla-bla:

    recipes.removeShaped(<minecraft:stick>);
    recipes.removeShapeless(<minecraft:stick>);

Bla-bla:

    recipes.removeShaped(<minecraft:stick>, [ [<*>], [<*>] ]);

    // removes all wool coloring recipes
    recipes.removeShapeless(<minecraft:wool:*>, [<minecraft:wool>]);


#### Добавление рецептов

    recipes.addShaped(<minecraft:iron_leggings>, [
        [<minecraft:iron_ingot>, <minecraft:iron_ingot>, <minecraft:iron_ingot>],
        [<minecraft:iron_ingot>, null, <minecraft:iron_ingot>],
        [<minecraft:iron_ingot>, null, <minecraft:iron_ingot>]
    ]);
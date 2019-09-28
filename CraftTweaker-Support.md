Fossils and Archeology Revival supports CraftTweaker to add or remove recipes for the Analyzer, Culture Vat, Sifter and Archeology Workbench.

In your recipes.zs,

`mods.fossils.recipes.addAnalyzerOutput(IItemStack iinput, IItemStack ioutput, float weight);`
`mods.fossils.recipes.removeAnalyzerInput(IItemStack iinput);//removes all recipes with this input`
`mods.fossils.recipes.addCultivateRecipe(IItemStack iinput, IItemStack ioutput);`
`mods.fossils.recipes.removeCultivateRecipe(IItemStack iinput);`
`mods.fossils.recipes.addCultivateFuel(IItemStack istack, int time);//adds in culture vat fuel, time is 6000 for full cycle`
`mods.fossils.recipes.removeCultivateFuel(IItemStack istack);`
`mods.fossils.recipes.addWorktableRecipe(IItemStack iinput, IItemStack ifuel, IItemStack ioutput);`
`mods.fossils.recipes.removeWorktableRecipe(IItemStack iinput);`
`mods.fossils.recipes.addSifterOutput(IItemStack iinput, IItemStack ioutput, float weight);`
`mods.fossils.recipes.removeSifterInput(IItemStack iinput);`

And would result in the following recipes:
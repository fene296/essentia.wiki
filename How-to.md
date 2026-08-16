### Add new EssenceExtractor Recipe:

Add Recipe in `/datagen/EssentiaRecipeProvider.java`:

``` java
private void essenceExtractorRecipes() {
     EssenceExtractorRecipeBuilder.extractRecipe(RecipeCategory.MISC,
             #Input Ressource#, #Amount#, #Output Crystal#, #Amount#)
             .duration(#Ticks #) //Optional -> (20ticks per second)
             .dust(#Dust Item#, #Amount#) //Optional -> (must have tag EssentiaTags.Items.MAGIC_DUST)
             .crystal(#Crystal Item#, #Amount#) //Optional -> (must have tag EssentiaTags.Items.CRYSTAL)
             .unlockedBy(getHasName(#Input Ressource#), has(#Input Ressource#))
             .save(output, "essentia:essence_extractor/#Output Crystal#_essence_from_#Input Ressource#");

}

```

Run `Data` to generate recipe json files before launching ...

---

### Add new Block/Item Tags:




### Add a Item/Block to Tag:


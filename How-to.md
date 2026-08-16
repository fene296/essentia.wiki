### Add new EssenceExtractor Recipe:

Add Recipe in ´/datagen/EssentiaRecipeProvider.java´:

``` java
private void essenceExtractorRecipes() {
     EssenceExtractorRecipeBuilder.extractRecipe(RecipeCategory.MISC,
                        #Input Ressource#, #Amount#,
                        #Output Crystal#, #Amount#)
                .unlockedBy(getHasName(#Input Ressource#), has(#Input Ressource#))
                .save(output, "essentia:essence_extractor/#Output Crystal#_essence_from_#Input Ressource#");

}

```



### Add new Block/Item Tags:




### Add a Item/Block to Tag:


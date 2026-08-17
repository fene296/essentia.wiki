### Add new EssenceExtractor Recipe:

Add Recipe in `/essentia/datagen/EssentiaRecipeProvider.java`:

``` java
private void essenceExtractorRecipes() {
     EssenceExtractorRecipeBuilder.extractRecipe(RecipeCategory.MISC,
             #Input Ressource#, #Amount#, #Output Crystal#, #Amount#)
             .duration(#Ticks#) //Optional -> (20ticks per second)
             .dust(#Dust Item#, #Amount#) //Optional -> (must have tag EssentiaTags.Items.MAGIC_DUST)
             .crystal(#Crystal Item#, #Amount#) //Optional -> (must have tag EssentiaTags.Items.CRYSTAL)
             .unlockedBy(getHasName(#Input Ressource#), has(#Input Ressource#))
             .save(output, "essentia:essence_extractor/#Output Crystal#_essence_from_#Input Ressource#");

}

```

Run `Data` to generate recipe json files before launching:

<img width="278" height="223" alt="image" src="https://github.com/user-attachments/assets/f26db656-3ef1-4a5a-988e-d751650ee0d6" />


---

### Add new Block/Item Tags:

Add new tag in `/essentia/tags/EssentiaTags.java`:

> Blocks: 
``` java
public staic class Blocks {
  public static final TagKey<Block> #TAG_NAME# = createTag("#TAG_NAME#");

  private static TagKey<Block> createTag(String name) {}
}
```

> Items:
``` java
public staic class Items {
  public static final TagKey<Item> #TAG_NAME# = createTag("#TAG_NAME#");

  private static TagKey<Item> createTag(String name) {}
}
```

---

### Add a Item/Block to Tag:

> Add Block-Tag in `/essentia/datagen/EssentiaBlockTagProvider.java`:

``` java
@Override
protected void addTags(HolderLookup.Provider provider) {
   tag(#TAG#) //EssentiaTags.Blocks.#TAG# || BlockTags.#TAG#
      .add(#BLOCK#); //EssentiaBlocks.getResourceKey(EssentiaBlocks.#BLOCK#.get()) || BlockIds.#BLOCK#
```

> Add Item-Tag in `/essentia/datagen/EssentiaItemTagProvider.java`:

``` java
@Override
protected void addTags(HolderLookup.Provider provider) {
   tag(#TAG#) //EssentiaTags.Items.#TAG# || ItemTags.#TAG#
      .add(#ITEM#); //EssentiaItems.getResourceKey(EssentiaItems.#ITEM#.get()) || ItemIds.#ITEM#
```

Run `Data` to generate recipe json files before launching:

<img width="278" height="223" alt="image" src="https://github.com/user-attachments/assets/f26db656-3ef1-4a5a-988e-d751650ee0d6" />





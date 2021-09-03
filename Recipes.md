Developer's Dream currently adds versions of four crucial recipe types that allow for the application of NBT data to their outputs.

`devsdream:crafting_shaped_nbt` and `devsdream:crafting_shapeless_nbt`:
* Add the `nbt` string to the result object containing the compound tag you want to apply to the resulting item.

`devsdream:stonecutting_nbt`:
* Add `nbt` string to the root object.

`devsdream:smithing_nbt`
* Add `nbt` string to the result object. The compound specified here will be merged into the output after the base's tags are copied over.
* Add optional `overrides` string array to the result object. These strings should be NBT paths. If the path is present on both the base and result items in the recipe (after the application of your `nbt` tag), the corresponding tag's value in the output will be overwritten by that of the base.
Basically:
1. Smithing table generates output item with no NBT tags based on `item`.
2. Smithing table copies NBT of the base item to the output item, if applicable.
3. Smithing table merges specified `nbt` compound into NBT of the output item.
4. For each override path found in both the base and output items, smithing table replaces value of output item with value of the base item.
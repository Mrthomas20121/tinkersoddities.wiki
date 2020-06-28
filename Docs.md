# Crafttweaker methods

## Zenscript methods
```zs
import mods.tinkersoddities;

var mat = tinkersoddities.getMaterial(string material);

// the amount is how much items is the IItemStack. (e.g : 4 for wood log)
mat.addRepairItem(string material, IItemstack stack, int amount);

// this method set the material representative item. it does not make the representative item a repair material
mat.setRepresentativeItem(string material, IOreDictEntry oredict);
mat.setRepresentativeItem(string material, IItemStack stack);

// make it craftable or not
mat.setCraftable(string material, boolean craftable);
// make it castable or not
mat.setCastable(string material, boolean castable);

// set the material fluid
mat.setFluid(String material, ILiquidStack stack);

// save the change
mat.build();
```
# Crafttweaker methods

## builder
return a material builder.
```zs
var builder = mods.tinkersoddities.getMaterial(string material);
```

## addRepairItem
```zs
builder.addRepairItem(string material, IItemstack stack, int amount);
```
the amount is how much items is the IItemStack. (e.g : 4 for wood log)

## setRepresentativeItem
this method set the material representative item. it does not make the representative item a repair material
```zs
builder.setRepresentativeItem(string material, IOreDictEntry oredict);
builder.setRepresentativeItem(string material, IItemStack stack);
```

## setCraftable
Make a material craftable or not.
```zs
builder.setCraftable(string material, boolean craftable);
```
## setCastable
Make a material Castable or not.
```zs
builder.setCastable(string material, boolean craftable);
```

## getFluid
get a material fluid. return a IliquidStack
```zs
builder.getFluid(string material);
```

## setFluid
set the material fluid
```zs
builder.setFluid(String material, ILiquidStack stack);
```

## build
apply the changes.
```zs
builder.build();
```
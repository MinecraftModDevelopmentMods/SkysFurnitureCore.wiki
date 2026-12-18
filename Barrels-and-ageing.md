A dairy mod can turn milk into curd without depending on a brewing mod. A winemaker can let a sealed barrel improve a drink without putting an ingredient slot in every barrel. The difference is what changes when the timer finishes.

## Which API do I need?

| What should happen? | Where to register it |
| --- | --- |
| Store a crop or grain in bulk | [BarrelBulkStorage](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Produce-trays-and-dry-goods) |
| The same fluid advances to another stage | Core's [FluidAgingRegistry](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/vessel/FluidAgingRegistry.java) |
| A sealed batch consumes fluid, optionally an item, and produces an item or fluid | Core's [BarrelAgingRegistry](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/vessel/BarrelAgingRegistry.java) |
| Introduce a drink to Iron Age Brewing, add a brewing ingredient or define a foudre recipe | Brewing's [BrewingContributionRegistry](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/blob/dcab4f6b5ad93f85859b34b8b62b09e4b32538ed/src/main/java/zone/moddev/mc/ironagebrewing/api/BrewingContributionRegistry.java) |

Register Core contributions during common init after the items and fluids exist. Brewing takes its contributions during init and finalises its catalogue later. Keep optional Brewing calls inside an integration class that only loads if `ironagebrewing` is present.

## Decide what the vessel can do

A simple fluid vessel starts with a capacity and a translated title. The following definition holds 16,000 mB.

```java
VesselDefinition barrel = VesselDefinition.builder()
    .fluidCapacityBuckets(16)
    .titleKey("container.examplefurniture.barrel")
    .build();
```

Use the [same definition](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/vessel/VesselDefinition.java) for the block and its `BarrelTile`. `FurnitureBlocks.barrel` creates a simple vessel. See `FurnitureBarrelBlock`, `HorizontalVesselBlock` and `StorageBarrelBlock` for other host behaviours.

- `allowBulkStorage()` enables dry goods on a storage barrel.
- `allowItemProcessing()` opts a vessel into sealed recipes. The processing controls also need a recipe for that vessel category.
- Fluid ageing works independently. A fluid with an ageing policy can progress in a sealed barrel without ingredient or result slots.

Registering a processing recipe leaves existing fluid-only designs alone. Installing Brewing doesn't turn an ordinary Iron Age Furniture barrel into a foudre. For what players see, read [Ageing and storage](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/Ageing-and-storage).

## Turn milk into curd

Here the dairy mod supplies the milk fluid and curd item. Pass registered objects, including a real Forge `Fluid`. A milk bucket item alone doesn't define that fluid. This example uses the standard `BarrelRecipe.BARREL` category on a vessel that has opted into processing.

```java
import net.minecraft.item.Item;
import net.minecraft.item.ItemStack;
import net.minecraft.util.ResourceLocation;
import net.minecraftforge.fluids.Fluid;
import net.minecraftforge.fluids.FluidStack;
import zone.moddev.mc.skysfurniturecore.api.vessel.BarrelAgingRegistry;
import zone.moddev.mc.skysfurniturecore.api.vessel.BarrelRecipe;

public final class DairyRecipes {
    public static void register(Fluid milk, Item curd) {
        FluidStack oneBucket = new FluidStack(milk, 1000);
        int sealedTicks = 20 * 60;

        BarrelAgingRegistry.register(new BarrelRecipe(
            new ResourceLocation("exampledairy", "milk_to_curd"),
            BarrelRecipe.BARREL,
            oneBucket, null,
            sealedTicks,
            null, new ItemStack(curd)));
    }
}
```

The first pair is the fluid and optional solid **input**. The second pair is the fluid and optional solid **output**. With the barrel sealed, one bucket becomes one curd after 1,200 loaded ticks, about a minute at 20 ticks per second. There is no solid ingredient and no liquid result.

For tanning, put the hide in the solid input and use tanning solution as the fluid. The [dairy and tanning example](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/probe/java/fixture/furniture/BarrelRecipeExample.java) shows both recipes using test items. Your mod supplies the actual ingredients, results and timings.

### Keep recipes unambiguous

- Use a unique recipe ID and keep it stable. A saved batch refers to it.
- A fluid input without a tag accepts that fluid at any NBT state. Supply a tag if the state matters. Solid ingredients match item, metadata and tags.
- To restrict a recipe to a special vat, override `BarrelTile.getAgingVesselType()` and use the same custom category in the recipe.
- Two matching recipes conflict. An active fluid-ageing policy can also compete with batch processing. Avoid overlapping rules and test full outputs and missing recipe providers.
- On a processing vessel, feed ingredients from above and extract results below. Test a simulated transfer first.

## Age a fluid in place

Implement `FluidAgingRegistry.Policy` and call `FluidAgingRegistry.register(fluid, policy)`. Keep the completed stage and progress towards the next stage under your own NBT keys.

| Method | Responsibility |
| --- | --- |
| `age(stack, ticks)` | Advance the live fluid and return whether it changed. |
| `canAgeFurther(stack)` | Stop at the last stage. |
| `progress(stack)` and `progressTotal(stack)` | Report the elapsed and required ticks for this stage. |
| `nextLevelName(stack)` | Name the next stage or return an empty string when complete. |
| `displayName(stack)` | Show the current stage in vessel screens and tooltips. |
| `resetToCurrentLevel(stack)` | Keep completed stages when the barrel opens and discard unfinished progress. |

`BarrelTile.getFluid()` returns a copy. Editing it won't change the tank. The ageing callback receives the live stack. `FluidAgingRegistry.copyAtCurrentLevel` gives you a separate copy without partial progress.

Seal a partly filled vessel, let it pass one stage, then open it partway through the second. Check the first stage survives opening, transfer and reload. Compare the fluid's tags as well as the name in the GUI.

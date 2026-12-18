An add-on can make a radish work on a table, in a market tray and in a dry-goods barrel. Each place has a different limit. A shelf needs room for each model, while a barrel can contain hundreds of radishes and draw just the visible pile.

## Add a crop to existing furniture

Call this during common init with your registered crop and seed items. The capacities and seed colour are choices for this example.

```java
import net.minecraft.item.Item;
import zone.moddev.mc.skysfurniturecore.api.surface.ShelfLayout;
import zone.moddev.mc.skysfurniturecore.api.surface.SurfaceContentRegistry;
import zone.moddev.mc.skysfurniturecore.api.surface.SurfaceSetting;
import zone.moddev.mc.skysfurniturecore.api.vessel.BarrelBulkStorage;

public final class Radishes {
    public static void register(Item radish, Item seeds) {
        SurfaceContentRegistry.Descriptor root =
            new SurfaceContentRegistry.Descriptor(SurfaceSetting.Category.MEAL, 0.22, 0.18)
                .withShelfLayout(ShelfLayout.PRODUCE_TRAY)
                .withProduceTray();

        SurfaceContentRegistry.register(radish, stack -> root);
        BarrelBulkStorage.registerItem(radish, 512);
        BarrelBulkStorage.registerGranularItem(seeds, 1024, 0xB8A26E);
    }
}
```

| Where you put it | What the example does |
| --- | --- |
| Table | Gives the radish a square footprint 0.22 blocks across and a height of 0.18 blocks. |
| Shelf | Arranges six radishes in two rows of three. |
| Produce tray | `withProduceTray()` lets a portable tray use those six positions. The layout name alone doesn't opt the crop in. |
| Dry-goods barrel | Stores up to 512 matching radishes or 1,024 matching seeds. The seed colour gives a continuous fill. |

The seed registration only covers the barrel. If you want seed packets on shelves too, give them a separate descriptor. For the radish, register a [client renderer](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Displaying-items) once so the hosts can draw the same three-dimensional model.

A barrel that accepts dry goods needs a vessel definition with `allowBulkStorage()`. Capacities range from 1 to 4,096 items. The barrel keeps a sample with metadata and NBT, so a second variety can't silently mix with the first. Use `BulkDisplayDefinition` to fit the visible pile inside the barrel. See [barrels and ageing](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Barrels-and-ageing) for fluids and recipes.

## Build your own trays and stand

If you only want a new crop to work with somebody else's trays, the registration above is enough. For your own furniture, start with [`ProduceFurnitureDefinition`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/display/ProduceFurnitureDefinition.java) in `api.display`. The stand reuses its tray's dimensions and model prefix.

```java
ProduceFurnitureDefinition tray = ProduceFurnitureDefinition.trayStack()
    .trayWidthPixels(13)
    .trayDepthPixels(12)
    .trayHeightPixels(8)
    .trayModelPrefix(new ResourceLocation("examplefurniture", "market_tray_"))
    .build();

ProduceFurnitureDefinition rack = ProduceFurnitureDefinition.rack()
    .trayDefinition(tray)
    .frameWidthPixels(16)
    .frameDepthPixels(16)
    .frameModelPrefix(new ResourceLocation("examplefurniture", "market_stand_"))
    .socket().heightPixels(2).tiltDegrees(10).clickBottomPixels(0).add()
    .socket().heightPixels(12).tiltDegrees(10).clickBottomPixels(10).add()
    .socket().heightPixels(22).tiltDegrees(10).clickBottomPixels(20).add()
    .build();
```

Two eight-pixel trays stack in one block. The two-block stand has three sockets. `heightPixels` places the bottom of a tray, `tiltDegrees` tips it and `clickBottomPixels` sets the lower edge of the clickable area. With these values, a click 11 pixels above the base selects the middle socket.

Supply your tray and frame models. For an `oak` wood suffix and a join mask of `0`, the prefixes above resolve to `examplefurniture:market_tray_oak` and `examplefurniture:market_stand_oak_0`.

Use `ProduceFurnitureBlock` with `ItemBlockProduceFurniture`. Return your registered tray block from the rack's `getTrayBlock()` hook. The [two furniture mods example](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/probe/java/fixture/furniture/FurnitureFamilyExample.java) shows how each mod can keep its own tray identity.

Try three different crops on the stand, remove the middle tray, save and reload. Check the top and bottom trays still have their original contents and the removed tray belongs to the right mod.

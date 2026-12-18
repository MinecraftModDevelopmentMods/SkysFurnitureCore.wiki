Suppose your mod adds a loaf of rye bread. You want it to sit on a dinner table, fill a shelf five loaves at a time and keep the name a player gave it on an anvil. The furniture needs to know how much space a loaf occupies, where the five loaves fit and how to draw each one.

## Describe the item on both sides

Use the `api.surface` package during common init. Pass the item that your mod has already registered to this method.

```java
public static void registerLoaf(Item loaf) {
    double width = 8.0 / 16;
    double height = 4.0 / 16;
    double depth = 4.0 / 16;

    AxisAlignedBB bounds = new AxisAlignedBB(
        -width / 2, 0, -depth / 2,
         width / 2, height, depth / 2);

    SurfaceContentRegistry.Descriptor bread =
        new SurfaceContentRegistry.Descriptor(SurfaceSetting.Category.MEAL, bounds)
            .withShelfLayout(ShelfLayout.BREAD_ROWS);

    SurfaceContentRegistry.register(loaf, stack -> bread);
}
```

`AxisAlignedBB` comes from `net.minecraft.util.math`. A descriptor's origin is the centre of the base of the item, with the bottom at Y zero. The example is eight model pixels wide, four deep and four high. The same bounds guide selection when the item rotates.

[`SurfaceContentRegistry`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/surface/SurfaceContentRegistry.java) asks the provider about an exact stack. If different metadata values have different shapes, return the right descriptor for each. Read the stack without changing it. Register an item only once. Exact registrations take precedence over `registerFallback` providers, which should return `null` for unfamiliar items.

## Pick the arrangement

The category decides what can share a table. For example, a `MEAL` can sit beside `DRINKWARE`. The layout controls how many items fit on one level of a modular shelving unit.

| [ShelfLayout](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/surface/ShelfLayout.java) | Per level | Arrangement |
| --- | ---: | --- |
| `BREAD_ROWS` | 5 | Three in front, two behind |
| `APPLE_TRAY` | 9 | Six below and three nestled on top |
| `PRODUCE_TRAY` | 6 | Two rows of three |
| `CARROT_TRAY` | 15 | Layers of six, five and four |
| `COOKIE_STACKS` | 6 | Two stacks of three |
| `INGOT_STACK` | 6 | A narrowing pile |
| `GEM_PLATTER` | 6 | An angled display with individual selection |
| `SIDE_BY_SIDE` | 2 | Two items beside one another |
| `TOOL` | 1 | One tool laid across the shelf |

The 1.10.2 API offers a fixed set of presets. Choose one by item or variant. A custom renderer can change the shape of the loaf, but adding a new arrangement with its own positions and click targets requires extending Core. [Portable trays and barrels](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Produce-trays-and-dry-goods) have their own acceptance rules.

## Draw the loaf on the client

Try the generic renderer first. A block model already has depth. A flat inventory sprite will usually need a separate model if you want a loaf with a crust and a rounded top.

For a custom model, follow [VanillaFoodRenderer](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/client/render/VanillaFoodRenderer.java). It stitches the textures, bakes a model and looks up the current model when drawing. Here is the drawing part for a model centred horizontally in the 16-pixel canvas with its base at pixel zero. Pass a model supplier that looks up the current baked model so resource reloads pick up changes.

```java
public static void registerLoafModel(Item loaf, Supplier<IBakedModel> model) {
    SurfaceRenderRegistry.register(loaf, (stack, context) -> {
        Minecraft client = Minecraft.getMinecraft();
        client.getTextureManager().bindTexture(TextureMap.LOCATION_BLOCKS_TEXTURE);

        GlStateManager.pushMatrix();
        try {
            GlStateManager.translate(context.x + context.itemX,
                context.y + context.blockSurfaceY + 0.5,
                context.z + context.itemZ);
            GlStateManager.rotate(context.yaw, 0, 1, 0);
            GlStateManager.color(1, 1, 1, 1);
            SurfaceRenderer.renderBakedItem(client.getRenderItem(), stack, model.get());
        } finally {
            GlStateManager.popMatrix();
        }
    });
}
```

`SurfaceRenderRegistry` and `SurfaceRenderer` live in `client.render`. The half-block offset accounts for the centred item model in [`renderBakedItem`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/client/render/SurfaceRenderer.java). Shelf and tray hosts apply their own arrangement transforms. Drawing a second row yourself here would repeat the whole row at every item position.

Use `withShelfHeightScale` to adjust vertical fit and selection together. Check the first and last loaves on both levels. If you can click the space above a loaf, or it sinks into the board, compare the bounds with the model's actual base and height.

## Handle clicks only when you need to

For ordinary food, the shelf handles placement and pickup. A homogeneous stack must match the first item's type, metadata and tags. If a player's inventory won't accept the item, direct pantry pickup leaves it on the shelf.

For something interactive, such as a vessel that can be filled, use [`SurfaceInteractionRegistry`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/surface/SurfaceInteractionRegistry.java). Check which displayed stack was hit, apply the change on the server, supply its exact drops and notify the host through `markSurfaceSettingChanged`. Rendering should never consume or create an item.

Placing food on ordinary Minecraft blocks is a separate feature. Registering your loaf here doesn't intercept every right-click on a vanilla block.

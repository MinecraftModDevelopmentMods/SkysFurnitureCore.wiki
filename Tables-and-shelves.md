A table needs a top to stand things on. A shelving unit needs several tops, each with its own contents. A tool rack needs specific places to hang tools. Core has a different way to describe each of these.

## Give a table a usable top

Extend [`TableBlock`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/block/TableBlock.java) and return a shared `TableDefinition` from `getTableDefinition()`. This small table stands three quarters of a block high.

```java
import net.minecraft.block.material.Material;
import zone.moddev.mc.skysfurniturecore.api.block.TableBlock;
import zone.moddev.mc.skysfurniturecore.api.surface.TableDefinition;

public final class SideTable extends TableBlock {
    private static final TableDefinition DESIGN = TableDefinition.builder()
        .topWidthPixels(14)
        .topHeightPixels(12)
        .topThicknessPixels(2)
        .cornerLegWidthPixels(2)
        .legInsetPixels(2)
        .build();

    public SideTable() {
        super(Material.WOOD, 5, 2);
    }

    @Override
    public TableDefinition getTableDefinition() {
        return DESIGN;
    }
}
```

Depth follows width here. The board runs from pixel 10 to pixel 12 and items rest at pixel 12. Use the same dimensions for your block model. `TableBlock` supplies a shared table tile when needed. A mod with its own saved tile ID can override `createTableTile()`.

For a lower design, see [`LowTableBlock`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/block/LowTableBlock.java). For a custom host, implement `SurfaceSettingHost` and supply the height, offsets, orientation and update callbacks. A `SurfaceDefinition` describes a named placement plane.

### Leave space for tall displays

If the display can occupy the space above its host, register one hidden [`SurfaceDisplayBlocker`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/surface/SurfaceDisplayBlocker.java) in your furniture namespace during common pre-init. All of your hosts can share it.

```java
SurfaceDisplayBlocker space = new SurfaceDisplayBlocker();
space.setRegistryName("examplefurniture", "display_space");
GameRegistry.register(space);
SurfaceDisplayBlocker.register("examplefurniture", space);
```

Leave this block out of the creative inventory and give it no item. Try a tall display with a solid block directly above the table, then clear the space and try again. Emptying the display should free the space.

## Give each shelf a name

A `ShelvingUnitBlock` uses [`ShelvingDefinition`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/surface/ShelvingDefinition.java) to locate its levels. This ten-pixel-deep case has two boards half a pixel thick.

```java
ShelvingDefinition shelves = ShelvingDefinition.builder()
    .depthPixels(10)
    .boardThicknessPixels(0.5)
    .level("lower").surfaceHeightPixels(1).add()
    .level("upper").surfaceHeightPixels(9).add()
    .build();
```

The board heights locate both the visible items and the areas the player clicks. The level names double as save tags by default. Keep `lower` and `upper` stable if you change the translated labels or move a board.

`ShelfDisplayDefinition` controls arrangements such as books, records and bottles. To place your own food or tools on an existing shelf, [register the item](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Displaying-items). You can do that without defining another furniture block.

## Other ways to display items

| Design | Where to start |
| --- | --- |
| A wall shelf that turns corners | `WallShelfBlock` and `WallShelfDefinition` share measurements between straight and corner pieces. |
| A bottle or tool rack | `BottleRackBlock` or `ToolRackBlock` uses `DisplayGridDefinition` for fixed positions and accepted items. |
| A sloping market stand | [Produce trays and dry goods](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Produce-trays-and-dry-goods) explains sockets and tray identity. |
| A vase with a flower | Use `FlowerContainerBlock` with a `FlowerContainerDefinition`. Register the item through `GlassVaseSurface.register(item, definition)` and bind `GlassVaseRenderer` on the client. |

For vases, put two of the same colour on a shelf, add a different flower to each and reload. The plant belongs to the individual stored item, so removing one should leave the other intact.

See [FurnitureFamilyExample](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/probe/java/fixture/furniture/FurnitureFamilyExample.java) for different table and shelf designs sharing the same Core installation.

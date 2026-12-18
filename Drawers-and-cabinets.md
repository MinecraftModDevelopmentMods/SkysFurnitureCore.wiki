For a bedside cabinet with two drawers, tell Core how big the frame is, give each drawer a name and a capacity, and decide whether the player can put anything on top.

## Build the cabinet

This block has two independent nine-slot inventories. The top projects one pixel beyond the body. Core works out the available drawer space after allowing for the feet, top and frame.

```java
import net.minecraft.block.material.Material;
import net.minecraft.block.state.IBlockState;
import net.minecraft.tileentity.TileEntity;
import net.minecraft.world.World;
import zone.moddev.mc.skysfurniturecore.api.block.StorageBlock;
import zone.moddev.mc.skysfurniturecore.api.storage.DrawerDefinition;
import zone.moddev.mc.skysfurniturecore.api.storage.PanelledFrameDefinition;
import zone.moddev.mc.skysfurniturecore.api.storage.StorageDefinition;
import zone.moddev.mc.skysfurniturecore.api.storage.StorageTile;

public final class BedsideCabinet extends StorageBlock {
    public static final StorageDefinition DESIGN = StorageDefinition.builder()
        .frame(PanelledFrameDefinition.builder()
            .bodyWidthPixels(12)
            .heightPixels(12)
            .topThicknessPixels(1.5)
            .topOverhangPixels(1)
            .cornerFeetPixels(2)
            .build())
        .drawer(DrawerDefinition.builder("upper")
            .titleKey("container.examplefurniture.upper_drawer")
            .inventoryRows(1)
            .build())
        .drawer(DrawerDefinition.builder("lower")
            .titleKey("container.examplefurniture.lower_drawer")
            .inventoryRows(1)
            .build())
        .topSurface("top")
        .build();

    public BedsideCabinet() {
        super(Material.WOOD, 5, 2);
    }

    @Override
    protected StorageDefinition getStorageDefinition() {
        return DESIGN;
    }

    @Override
    public TileEntity createTileEntity(World world, IBlockState state) {
        return new Tile();
    }

    public static final class Tile extends StorageTile {
        public Tile() {
            super(DESIGN);
        }
    }
}
```

Keep the definition static. Minecraft can ask for the drawer properties while the block's superclass constructor is running. An instance field initialised after `super(...)` would still be empty.

## Register it in your mod

Register the block and its `ItemBlock` during [common pre-init](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Your-first-chair). Register its tile once with `GameRegistry.registerTileEntity(BedsideCabinet.Tile.class, "examplefurniture:bedside_cabinet")`. The public no-argument tile constructor lets Forge rebuild it from a world save. Set up [display space](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Tables-and-shelves) for the top.

Put these titles in your own `lang/en_US.lang`.

```properties
container.examplefurniture.upper_drawer=Upper Drawer
container.examplefurniture.lower_drawer=Lower Drawer
```

The drawer keys `upper` and `lower` identify saved inventories. You can rename the visible titles freely. Changing the keys needs a migration. See [Iron Age Furniture's bedside cabinet](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/blob/052f37ffebe063bea265d3b241d11312777c9585/src/main/java/zone/moddev/mc/ironagefurniture/api/Blocks/BedsideCabinet.java) for a design shared with a model generator.

## Make the drawers move

The declaration order runs from the top down. If you want a shallow top drawer, set `frontHeightPixels` on that drawer and let the next drawer fill the remaining height. Inventory rows determine capacity independently of the visible front.

Core counts viewers and supplies `upper_open` and `lower_open`. In your multipart blockstate JSON, show the closed front when its property is false and the extended drawer when true. Use `FurnitureClient.registerMultipartModel(block)` in client model setup for this mapping. Open one drawer from two clients and close one screen. It should stay open for the other player.

Use [`StorageDefinition.getFrameParts()`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/storage/StorageDefinition.java) and the resolved [drawer dimensions](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/storage/DrawerDefinition.java) for your model generator. `FurnitureAppearance` can refer to parent texture slots such as `#planks` and `#log` for generated JSON. The parent chooses the wood variant. A [dynamically rendered wardrobe](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Building-a-wardrobe) needs concrete texture names.

## Choose a different container

| What you're building | Start with |
| --- | --- |
| Drawers that pair horizontally | `JoinedStorageBlock` and `JoinedStorageTile`. Each half still owns its inventory. Sneak placement saves a preference to stay separate horizontally. |
| A cupboard with a door | `CabinetBlock`, `CabinetTile` and `ContainerDefinition` for capacity, joining, access and the surface. |
| A crate players can carry | `CrateBlock`, `CrateTile` and `ItemBlockCrate`. Use the specialised item to preserve packed contents. |
| A bench with storage under the seat | `StorageBenchBlock` and `StorageBenchTile` with the matching packed item format. |
| Several cupboards and drawers in one structure | [Build a wardrobe](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Building-a-wardrobe) with a row and column layout. |

For hoppers and pipes, use the tile's Forge item handler on the appropriate face. Try both insertion and extraction with a named stack. The [testing guide](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Testing-and-troubleshooting) covers simulation and remainders.

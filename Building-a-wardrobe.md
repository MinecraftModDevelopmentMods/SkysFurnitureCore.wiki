This wardrobe is three blocks wide and three blocks high. A double door opens onto one large inventory, a single door opens onto a shelved cupboard and each of the six drawers opens separately.

```text
          column 0      column 1      column 2
        +---------------------------+-------------+
        |                           |             |
        |        Double doors       | Single door |  2 blocks
        |         108 slots         |   54 slots  |
        |                           |             |
        +-------------+-------------+-------------+
        |  Upper left |  Upper mid  | Upper right |  8 pixels
        +-------------+-------------+-------------+
        |  Lower left |  Lower mid  | Lower right |  8 pixels
        +-------------+-------------+-------------+
```

## Lay out the eight inventories

`StorageLayoutDefinition` declares rows **from the bottom up**. Columns start at zero. The double-door cupboard begins at column 0 and spans two columns. The next cupboard therefore begins at column 2.

This method belongs in your design class. Import `FurnitureAppearance` from `api.appearance` and `StorageLayoutDefinition` and `StorageCellDefinition` from `api.storage` under `zone.moddev.mc.skysfurniturecore`.

```java
public static StorageLayoutDefinition wardrobe() {
    StorageLayoutDefinition.Builder layout = StorageLayoutDefinition.builder()
        .columns(3)
        .depthPixels(14)
        .row("lower").heightPixels(8)
        .row("upper").heightPixels(8)
        .row("cupboards").heightBlocks(2)
        .appearance(FurnitureAppearance.builder()
            .woodTexture("minecraft:blocks/planks_oak")
            .handleTexture("minecraft:blocks/iron_block")
            .build())
        .cell(StorageCellDefinition.cupboard("wide")
            .titleKey("container.examplefurniture.wardrobe")
            .row("cupboards").column(0).columnsWide(2)
            .chestCapacity(4).doubleDoors().build())
        .cell(StorageCellDefinition.cupboard("narrow")
            .titleKey("container.examplefurniture.shelves")
            .row("cupboards").column(2)
            .chestCapacity(2).internalShelves(3).build());

    String[] positions = {"left", "middle", "right"};
    for (String row : new String[] {"lower", "upper"}) {
        for (int column = 0; column < positions.length; column++) {
            String key = row + "_" + positions[column];
            layout.cell(StorageCellDefinition.drawer(key)
                .titleKey("container.examplefurniture." + key)
                .row(row).column(column).inventoryRows(1).build());
        }
    }

    return layout.build();
}
```

One chest holds 27 stacks. The large cupboard has 12 rows, so Core pages its inventory. The three internal shelves on the right divide the model visually. The player still opens one 54-slot inventory. Six nine-slot drawers bring the total to **216 slots across eight inventories**.

Add eight translation entries to your mod. For example, `container.examplefurniture.upper_left=Upper Left Drawer` labels the drawer whose saved key is `upper_left`.

## Connect the layout to the world

1. Build the layout once in a static field. Extend [`GridStorageBlock`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/block/GridStorageBlock.java) and return it from `getLayoutDefinition()`.
2. Extend [`GridStorageTile`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/storage/GridStorageTile.java). Give it a public no-argument constructor that passes the same layout to `super`. Return a new tile from `createTileEntity` and register the tile ID in your namespace.
3. Register one [`StoragePartBlock`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/block/StoragePartBlock.java) and return it from `getPartBlock()`. Core already registers the shared part tile. The part block needs a stable ID and no item.
4. Register your controller block and its [`ItemBlockGridStorage`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/item/ItemBlockGridStorage.java). The specialised item checks the entire footprint before placing the wardrobe.

The controller owns all contents. The other eight block positions point back to it. Clicking a door or accessing a part with a hopper routes the action to the controller. Core draws the panels from the layout using the supplied atlas textures. Supply the inventory artwork in your mod.

For a complete example in a content mod, compare Iron Age Furniture's [wardrobe definition](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/blob/052f37ffebe063bea265d3b241d11312777c9585/src/main/java/zone/moddev/mc/ironagefurniture/api/Blocks/StorageExampleWardrobe.java) with its [registration code](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/blob/052f37ffebe063bea265d3b241d11312777c9585/src/main/java/zone/moddev/mc/ironagefurniture/init/StorageExampleInitialiser.java).

## Design limits

The [layout builder](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/storage/StorageLayoutDefinition.java) checks for gaps and overlaps. A layout can be up to eight columns wide and eight blocks high, with up to 64 cells. Each cell has 1–24 rows of nine slots. The 216-slot limit applies **per cell**. A drawer can't have cupboard shelves.

## Check the awkward cases

Place the wardrobe against a wall in all four directions. Obstruct one upper corner and try placing it again. A failed placement should leave no parts behind. Fill the second page of the wide cupboard, put a different named item in each drawer, reload, then break a corner. Check each item comes back once.

For a smaller piece with a usable top, see [drawers and cabinets](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Drawers-and-cabinets).

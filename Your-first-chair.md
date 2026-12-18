Here's a small oak chair you can register in an existing Forge mod. It has a 14-pixel square seat, a backrest and a working seat for one player. The example uses `examplefurniture` as the mod ID.

## Register the block and its item

Put `OakChair.java` in your common code. Call `OakChair.register()` once during pre-init, before registering the item model.

```java
import net.minecraft.block.material.Material;
import net.minecraft.creativetab.CreativeTabs;
import net.minecraft.item.ItemBlock;
import net.minecraft.util.ResourceLocation;
import net.minecraftforge.fml.common.registry.GameRegistry;
import zone.moddev.mc.skysfurniturecore.api.FurnitureBlocks;
import zone.moddev.mc.skysfurniturecore.api.seating.ChairBlock;
import zone.moddev.mc.skysfurniturecore.api.seating.SeatDefinition;
import zone.moddev.mc.skysfurniturecore.api.seating.SeatFrameDefinition;

public final class OakChair {
    public static final SeatFrameDefinition FRAME = SeatFrameDefinition.builder()
        .seatWidthPixels(14)
        .seatTopHeightPixels(7)
        .backHeightAboveSeatPixels(9)
        .build();

    public static final ChairBlock BLOCK = FurnitureBlocks.chair(
        new ResourceLocation("examplefurniture", "oak_chair"),
        CreativeTabs.DECORATIONS, Material.WOOD,
        SeatDefinition.builder().frame(FRAME).build());

    public static void register() {
        GameRegistry.register(BLOCK);
        GameRegistry.register(new ItemBlock(BLOCK).setRegistryName(BLOCK.getRegistryName()));
    }
}
```

Add your usual package declaration. [FurnitureBlocks](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/FurnitureBlocks.java) sets the name and creative tab. Forge registers the result under your mod ID. Core handles the click, rider and collision. Your mod chooses the model and any crafting recipe.

## Bind the item on the client

In your client proxy's pre-init method, after common registration, use `net.minecraftforge.client.model.ModelLoader`, `net.minecraft.item.Item` and `net.minecraft.client.renderer.block.model.ModelResourceLocation`.

```java
ModelLoader.setCustomModelResourceLocation(
    Item.getItemFromBlock(OakChair.BLOCK), 0,
    new ModelResourceLocation(OakChair.BLOCK.getRegistryName(), "inventory"));
```

## Give it a model

Create the following files under `src/main/resources/assets/examplefurniture/`. Replace `examplefurniture` throughout if you use a different mod ID.

**`lang/en_US.lang`**

```properties
tile.examplefurniture.oak_chair.name=Oak Chair
```

**`blockstates/oak_chair.json`**

```json
{
  "variants": {
    "facing=north": { "model": "examplefurniture:oak_chair" },
    "facing=east":  { "model": "examplefurniture:oak_chair", "y": 90 },
    "facing=south": { "model": "examplefurniture:oak_chair", "y": 180 },
    "facing=west":  { "model": "examplefurniture:oak_chair", "y": 270 }
  }
}
```

**`models/item/oak_chair.json`**

```json
{
  "parent": "examplefurniture:block/oak_chair",
  "display": {
    "gui": { "rotation": [30, 225, 0], "scale": [0.62, 0.62, 0.62] }
  }
}
```

**`models/block/oak_chair.json`**

The seat runs from pixel 6 to 7, with the back just outside its north edge. The four short legs finish at the underside of the seat. The texture references use vanilla oak.

```json
{
  "parent": "block/block",
  "textures": {
    "particle": "blocks/planks_oak",
    "wood": "blocks/planks_oak"
  },
  "elements": [
    {
      "from": [1, 6, 1],
      "to": [15, 7, 15],
      "faces": {
        "down": { "texture": "#wood" },
        "up": { "texture": "#wood" },
        "north": { "texture": "#wood" },
        "south": { "texture": "#wood" },
        "west": { "texture": "#wood" },
        "east": { "texture": "#wood" }
      }
    },
    {
      "from": [1, 0, 0],
      "to": [15, 16, 1],
      "faces": {
        "down": { "texture": "#wood" },
        "up": { "texture": "#wood" },
        "north": { "texture": "#wood" },
        "south": { "texture": "#wood" },
        "west": { "texture": "#wood" },
        "east": { "texture": "#wood" }
      }
    },
    {
      "from": [1, 0, 1],
      "to": [3, 6, 3],
      "faces": {
        "down": { "texture": "#wood" },
        "up": { "texture": "#wood" },
        "north": { "texture": "#wood" },
        "south": { "texture": "#wood" },
        "west": { "texture": "#wood" },
        "east": { "texture": "#wood" }
      }
    },
    {
      "from": [13, 0, 1],
      "to": [15, 6, 3],
      "faces": {
        "down": { "texture": "#wood" },
        "up": { "texture": "#wood" },
        "north": { "texture": "#wood" },
        "south": { "texture": "#wood" },
        "west": { "texture": "#wood" },
        "east": { "texture": "#wood" }
      }
    },
    {
      "from": [1, 0, 13],
      "to": [3, 6, 15],
      "faces": {
        "down": { "texture": "#wood" },
        "up": { "texture": "#wood" },
        "north": { "texture": "#wood" },
        "south": { "texture": "#wood" },
        "west": { "texture": "#wood" },
        "east": { "texture": "#wood" }
      }
    },
    {
      "from": [13, 0, 13],
      "to": [15, 6, 15],
      "faces": {
        "down": { "texture": "#wood" },
        "up": { "texture": "#wood" },
        "north": { "texture": "#wood" },
        "south": { "texture": "#wood" },
        "west": { "texture": "#wood" },
        "east": { "texture": "#wood" }
      }
    }
  ]
}
```

## Try it in a world

Look in Decoration Blocks or use `/give @p examplefurniture:oak_chair`. Place it in each direction, right-click to sit and sneak to dismount. Check that the selected backrest follows the visible back. Have a second player try to sit while the chair is occupied.

For a family of chairs, use `FRAME.getModelParts()` in your model generator. It returns boxes in block units. Multiply each coordinate by 16 for a JSON element. For this chair, `seat` and `back` come from the frame and the four decorative legs are your design.

**Next** · [Benches and multipart furniture](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Benches-and-multipart-furniture)

For a small lamp that switches on and off, one block ID with a lit flag can be enough. A wall lantern with a floor version, removable contents or several light sources needs a few more decisions.

## Choose a light

| What the player can do | Base to use |
| --- | --- |
| Toggle a single lamp | [LampBlock](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/block/LampBlock.java) |
| Place a light on a supported face and switch between related block forms | [SupportedLightBlock](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/lighting/SupportedLightBlock.java) |
| Put a source into an empty holder | `LightMountBlock` or `WallLightMountBlock` |
| Increase the number of sources on a holder | `ClusterLightMountBlock` or `WallClusterLightMountBlock` |

Each form owns its own definition. A wall and a floor model can share the same activation rules even if their shapes differ. Use suppliers for links so the first block you construct can refer to one that you register later.

## Light a floor lantern

This helper builds the **unlit** definition for a `SupportedLightBlock`. Pass a supplier for your registered lit variant. Both blocks need the shared facing property. `Link` is `LightDefinition.Link` and `Mount` is `LampBlock.Mount`.

```java
public static LightDefinition unlitLantern(Supplier<Block> litVariant) {
    LightGeometry shape = LightGeometry.rotated(EnumFacing.NORTH,
        new AxisAlignedBB(0.25, 0, 0.25, 0.75, 0.75, 0.75));

    return LightDefinition.builder()
        .geometry(shape)
        .mount(Mount.FLOOR)
        .brightness(0)
        .link(Link.LIT, litVariant)
        .useItem(stack -> LightDefinition.matches(stack, Blocks.TORCH), Link.LIT)
        .useTool(stack -> stack.getItem() == Items.FLINT_AND_STEEL, Link.LIT, 1)
        .poweredTransition(Link.LIT, 2)
        .build();
}
```

Return the definition from `getLightDefinition()`. The lantern here is eight pixels square and twelve high. The geometry uses block coordinates. If a delicate model is difficult to click, [LightGeometry](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/lighting/LightGeometry.java) lets you give it a larger click target while keeping the collision narrow.

A torch lights this lantern and stays in the player's hand. Flint and steel costs one durability outside Creative. A powered transition schedules a check two ticks later. For a holder that should take an item from the player, use the mount's `insert` rule. [LightDefinition](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/lighting/LightDefinition.java) explains the different uses of each link.

Give the lit variant the same geometry, its own brightness from 0 to 15 and the effect key you want. Link back to `UNLIT` and declare how to extinguish it if you want that action. Use `Link.ITEM` for a shared public drop when a different block represents the lit state.

## Put the flame on the wick

Use the same `ResourceLocation` for the lit definition's `effectKey` and the following client registration. The position is in model pixels and follows the facing.

```java
LightEffectRegistry.register(new ResourceLocation("examplefurniture", "lantern"),
    FlameEffect.builder()
        .position(LightEffectPosition.builder()
            .xPixels(8).heightPixels(12).zPixels(8).build())
        .flameScale(0.7F)
        .smokeChance(4)
        .smokeRisePixels(1)
        .build());
```

`LightEffectPosition` is in `api.lighting`. `LightEffectRegistry` and `FlameEffect` are in `client.particle`. A lantern can emit light without a particle callback. For a model authored facing south, set `modelFacing(EnumFacing.SOUTH)` on the `LightEffectPosition` builder.

## Several lights on one mount

Set `capacity` to the maximum number of sources and `contentCount` to the number currently installed. Link the holder and source items, then supply `countVariants` and, for wall mounts, `wallCountVariants`. Those functions select a registered form given the new count and lit state. The [six-source example](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/probe/java/fixture/furniture/ClusterLightExample.java) uses sea lanterns and custom controls.

## Show a lamp on furniture

A lamp displayed on a shelf is an item inside the shelf's tile. There is no separate lantern block there to run its particle callback. Register [a surface attachment](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/surface/SurfaceAttachmentDefinition.java) with a stable saved name, an item template and a light level in common code. Register its particles or sounds through the client `SurfaceEffectRegistry`, which receives the item's orientation and scale.

Only enable `allowEmbedding()` for an attachment your host's model states can display. Keep `restoreLegacyItem()` for migrations where the old save recorded the state but omitted the item.

**Check in game** · Turn the lantern in each direction, light it with each control, remove its support and count the drops. Compare the flame position on the floor and on a [shelf](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Tables-and-shelves).

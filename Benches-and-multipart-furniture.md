A bench can be one block long today and five blocks long tomorrow. A tall chair or bed has a fixed set of pieces that must be placed together. Choose a base that matches what happens when the player breaks one piece.

## A bench that joins its neighbours

For a plain bench, use `BenchBlock`. For a bench with a back, use `BackBenchBlock`. Both inherit the joining behaviour of `ConnectedBenchBlock`. The factories [`FurnitureBlocks.bench` and `backBench`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/FurnitureBlocks.java) accept the same arguments as [the chair factory](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Your-first-chair).

Here is a frame for a backed bench. The seat is 14 pixels wide. Its one-pixel arms sit outside the seat, so the complete bench spans a block.

```java
SeatDefinition bench = SeatDefinition.builder()
    .frame(SeatFrameDefinition.builder()
        .seatWidthPixels(14)
        .seatTopHeightPixels(7)
        .backHeightAboveSeatPixels(9)
        .armHeightAboveSeatPixels(4)
        .armsOutsideSeat()
        .build())
    .build();
```

Use [`SeatFrameDefinition.getModelParts(type)`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/seating/SeatFrameDefinition.java) when generating the four models. The frame omits arms on joined edges and extends the seat to meet its neighbour. If your model has extra trim or legs, make the same decision for those parts. Put three benches together, remove the middle one and reload the world. The two remaining seats should each have both ends.

### Upholstery

Use `PaddedBenchBlock` or `PaddedBackBenchBlock` for colour variants. Register your namespace with the client-side `PaddedBenchModelLoader` and supply your own models. For multipart upholstered chairs use `UpholsteryModelLoader.register(namespace, inventoryModelName)`. Sharing a block across colours saves registry IDs on 1.10.2. Check both the colour of the placed block and the item returned when you break it.

## A tall chair

Extend `MultiPartChairBlock` for a chair that occupies several vertical blocks. Give your design a part property, an ordered list of parts and a shape for each part. Core checks placement, finds the seat for a click and removes the assembly together.

The default encoding uses two bits for facing and two bits for the part. That gives you four horizontal facings and up to four parts in one block ID. The [four-part chair example](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/probe/java/fixture/furniture/TallSeatExample.java) shows how to name those parts and supply their shapes. Preserve your original codec if your mod already stores the bits in another order.

## A double bed with a canopy

1. Use [`BedFrameDefinition`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/bedding/BedFrameDefinition.java) to describe the mattress, pillow, posts and canopy. Reuse its named pieces when building your models.
2. Extend `MultipartBedBlock` for the design. In [`BedDefinition`](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/main/java/zone/moddev/mc/skysfurniturecore/api/bedding/BedDefinition.java), describe the footprint in columns. A normal column has a head and foot. Add upper states for a canopy.
3. Give the parts their frame-derived bounds, support rules and sleeping targets. A click on a post must lead to the right sleeping position.
4. If the parts and facings no longer fit in four metadata bits, declare a hidden block with `hiddenBlock(key, registryId)`. Select that key on the relevant column or part. After registering the visible bed, call `registerHiddenBlocks` with a callback to record each registered block in your own catalogue.

Core creates the hidden block and delegates state handling to the bed. The player needs only the visible item. Keep the hidden registry name stable too, as it appears in the world save.

Test placement with one obstructed corner, sleep from each side, then break an upper piece. Check the footprint is clear and the correct bed drops once. See [testing and troubleshooting](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Testing-and-troubleshooting) for save checks.

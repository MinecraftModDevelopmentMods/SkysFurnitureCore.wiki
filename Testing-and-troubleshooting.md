If a player puts an enchanted axe in the bottom drawer and a named bottle on top, those are the two items they expect to get back after an update. Use distinctive items like these when testing. Two ordinary stacks of planks can hide a surprising number of mistakes.

## When something goes wrong

| Symptom | First thing to check |
| --- | --- |
| Forge says `skysfurniturecore` is missing | Install [the matching runtime](https://www.curseforge.com/minecraft/mc-mods/skysfurniturecore/files/10394577) on both sides. Check the Minecraft version and the version range required by the content mod. |
| Eclipse finds a method but has no hover help | Attach the matching [sources](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Getting-started) to the development JAR. |
| The client starts but a dedicated server fails to load a class | Look for a client renderer, model or screen referenced from a common field, constructor or event handler. |
| A definition is null while the block is constructed | Return a static definition. A base constructor can call your override before instance fields are initialised. |
| A block is purple and black | Check the namespace, path, case, blockstate variants and texture references. Check the inventory model binding separately. |
| A drawer opens its GUI but the model stays shut | Match the drawer key to the generated open property and check the multipart state mapper. |
| A display floats or the click misses | Compare the model base, the host's height and the descriptor's bounds. A pixel is 1/16 of a block. Check all facings. |
| A crop works on a shelf but a tray refuses it | Check both the shelf layout and `withProduceTray()`. A barrel has a [separate registration](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Produce-trays-and-dry-goods). |
| A barrel has no ingredient slots | Check the vessel's processing option and matching recipe category. [Fluid ageing](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Barrels-and-ageing) works without slots. |
| A second mod causes duplicate registration errors | Check that only one provider claims an exact item. Register once during initialisation, before Core closes its registries. |

## Check automation without losing items

Offer 12 items to a slot with space for five. First simulate the insertion, then repeat it for real.

- Forge's `IItemHandler.insertItem` returns the **remainder**. Expect seven back both times. Complete acceptance returns `null` in 1.10.2.
- A method such as `BarrelBulkStorage.deposit` returns the **accepted count**. For the same space it returns five.
- Simulation must leave the source and destination unchanged. On the real transfer, remove five from the source once and verify the destination gained five.
- Repeat on the front, back, top and bottom. The face a player opens and the faces a hopper can feed may differ.

For fluids, measure the amount at each end and compare tags. A correct total can still conceal a lost ageing stage. For multiplayer, keep two screens open on one drawer. Closing one screen should leave the drawer open for the second viewer.

## Protect existing worlds

1. Work with a copy of the old save and its matching mods. Record a few positions, directions, variants and contents before upgrading.
2. Keep the saved block and item names, tile IDs, entity IDs and metadata meanings. This includes hidden bed parts and display reservations. A Java class rename doesn't migrate a save.
3. Check named inventories, shelf tags, packed items and both completed and partial ageing. If a key has changed, provide a migration before loading the old data.
4. Save, stop and reload again. Test pickup and survival drops. Break a different part of each multiblock and look for duplicates and orphaned blocks.

## Run Core's example mods

If you're developing Core itself, run the following in the [1.10.2 source checkout](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/tree/master-1.10).

```powershell
.\gradlew.bat check build
.\gradlew.bat renameProbeJar
```

The first command runs local checks and builds Core. The second packages the [example mods](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/tree/master-1.10/src/probe/java/fixture/furniture) for a dedicated server.

**Use a new disposable world.** These examples deliberately place furniture and change inventories. Put only Core's runtime and `build/probe/furniture-core-probe.jar` in a clean Forge 12.18.3.2511 server's `mods` folder. Use Java 8. Leave Iron Age Furniture and Brewing out of this test, as it checks that other mods can use Core independently.

Wait for the delayed lighting check before stopping the server. Look for all three messages and read the complete log for exceptions.

```text
SKYS FURNITURE CORE STANDALONE PROBE PASSED
SKYS FURNITURE CORE TWO CONTENT MODS PROBE PASSED
SKYS FURNITURE CORE GENERIC CLUSTER PROBE PASSED
```

Run your own mod separately with and without each optional integration. The server checks can't tell you whether the model touches the tabletop or a flame lines up with its wick.

If you [report a problem](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/issues), include Minecraft, Forge and mod versions, the furniture involved, the steps to reproduce it and the relevant log excerpt.

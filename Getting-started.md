You can build a furniture mod using just Forge and Skys Furniture Core. If you're adding an item to someone else's furniture, you can start with the same dependency and go straight to [displaying items](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Displaying-items).

## Add Core to a Forge project

These examples use Minecraft **1.10.2**, Forge **12.18.3.2511**, MCP **stable 29-1.10.2** and Java 8 bytecode. Add the MMD repository and development dependency to your Gradle build.

```groovy
repositories {
    maven {
        url = uri('https://maven.moddev.zone/releases/')
        content { includeModule('zone.moddev.mc', 'skys-furniture-core') }
    }
}

dependencies {
    implementation 'zone.moddev.mc:skys-furniture-core:0.1.0.110021:deobf'
}
```

The `deobf` classifier gives you Minecraft's readable development names. Keep Core on the classpath when remapping your own mod. Distribute your own classes and assets in your JAR and list Core as a separate required dependency.

## Tell Forge when to load your mod

Add the following entry to the `dependencies` string of your existing `@Mod` declaration. Separate multiple Forge rules with a semicolon.

```text
required-after:skysfurniturecore@[0.1.0.110021,0.2)
```

Forge loads Core first. The range includes `0.1.0.110021` and excludes `0.2`. Use a narrower range if your mod needs a particular build. On CurseForge, add **Skys Furniture Core** (project `1882883`) as a required dependency.

| Where | Which file to use |
| --- | --- |
| A player's client or a dedicated server | [Runtime JAR on CurseForge](https://www.curseforge.com/minecraft/mc-mods/skysfurniturecore/files/10394577) |
| The development workspace | [Development JAR](https://maven.moddev.zone/releases/zone/moddev/mc/skys-furniture-core/0.1.0.110021/skys-furniture-core-0.1.0.110021-deobf.jar), normally resolved by Gradle |
| Open Declaration and hover help in Eclipse | [Matching sources](https://maven.moddev.zone/releases/zone/moddev/mc/skys-furniture-core/0.1.0.110021/skys-furniture-core-0.1.0.110021-sources.jar) |
| Offline API reference | [Javadoc archive](https://maven.moddev.zone/releases/zone/moddev/mc/skys-furniture-core/0.1.0.110021/skys-furniture-core-0.1.0.110021-javadoc.jar) |

If Eclipse shows a method signature without its documentation, check the source attachment for the Core dependency. With a local file dependency, attach the matching sources manually or use the [Eclipse classpath example](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/docs/GETTING_STARTED.md). Only the runtime JAR belongs in a player's `mods` folder.

## What goes where?

| Stage | What to do |
| --- | --- |
| Common pre-init | Register your blocks, items and any custom tile or entity IDs. |
| Common init | Contribute items, layouts and vessel recipes after their ingredients exist. |
| Client setup | Bind item models during client pre-init. Register renderers and effects in client code. |
| Core post-init | Core closes its surface and vessel registries. Finish contributions before this point. |
| During play | Apply changes to the world and inventories on the server. Use the client to draw the result. |

Keep `net.minecraft.client` and Core's `client` classes out of common initialisation. In a single-player game those classes are available even if you've put the registration in the wrong place. A dedicated server will expose the mistake.

## Reading the examples

The public API starts at `zone.moddev.mc.skysfurniturecore.api`. Look in `seating` and `bedding` for seats and beds, `storage` for inventory layouts and `surface` for displayed items. Many of the block bases live in `api.block`. The [example mod](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/src/probe/java/fixture/furniture/FurnitureExample.java) shows how the registrations fit together.

| If a method takes… | How to measure it |
| --- | --- |
| Model pixels | 16 pixels make one block. A top at 12 pixels is 0.75 blocks high. |
| A block's bounding box | Measure in blocks from the corner of the block. The usual range is 0 to 1. |
| An item's surface bounds | Measure from the centre of its base. An item four pixels wide runs from −0.125 to +0.125 on X. |
| An angle | Use degrees. Check the original direction of the model before rotating it. |
| A fluid quantity | One Forge bucket holds 1,000 millibuckets (mB). |
| A duration | 20 loaded ticks take one second at normal server speed. |

Use the same definition for geometry, placement and model generation wherever possible. For example, raising a table should also raise the surface the plates sit on. See the [API conventions](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/blob/master-1.10/docs/API_CONVENTIONS.md) for the full package list and coordinate systems.

## Working on Core itself

For the [Core source project](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/tree/master-1.10), run the wrapper with Java 17 and configure a Java 8 toolchain. Import the project into Eclipse as an existing Gradle project. A Gradle refresh prepares `runClient`, `runServer` and `runClientJei`. You can also run `.\gradlew.bat prepareEclipse`. The JEI client uses a separate game directory.

A mod consuming Core can use its own Forge project and launches. It doesn't need a local checkout of Core.

**Next** · [Build your first chair](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Your-first-chair) or [give a crop a shelf layout](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Produce-trays-and-dry-goods).

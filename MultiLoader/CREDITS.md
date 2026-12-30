# Licenses and credits

Alloy's own code is All Rights Reserved (see `LICENSE`). The parts below keep their own licenses.

## Code from Minecraft Forge and NeoForge: LGPL 2.1
Everything in a folder named `lgpl` (such as `src/lgpl` or `v1182/lgpl`) was copied or adapted from one of these projects and stays under the GNU Lesser General Public License, version 2.1 (`licenses/LGPL-2.1.txt`). Each file says where it came from and that it was changed.

- **Minecraft Forge** and Forge Mod Loader, by Forge Development LLC and contributors: https://github.com/MinecraftForge/MinecraftForge (notes in `licenses/Forge-LICENSE.txt` and `licenses/Forge-1.12-LICENSE.txt`)
- The packs for older versions use Forge 25.0.223 (1.13.2, `pack113`), 28.2.26 (1.14.4, `pack114`), 31.2.57 (1.15.2, `pack115`), 36.2.42 (1.16.5, `pack116`), 37.1.1 (1.17.1, `pack117`), 40.3.0 (1.18.2, `pack118`), 41.1.0, 42.0.9, 43.5.0, 44.1.23 and 45.4.5 (1.19, 1.19.1, 1.19.2, 1.19.3 and 1.19.4, `pack119`) and 47.4.10, 48.1.0 and 49.2.0 (1.20.1, 1.20.2 and 1.20.4, `pack120`). Their `lgpl/resources/alloy/patch` files hold only what Forge adds to the game's classes, never the game's own code.
- The packs for 1.12.2 to 1.11 (`compat112`, `compat111`) use Forge 14.23.5.2860 (1.12.2), 14.22.1.2485 (1.12.1), 14.21.1.2443 (1.12), 13.20.1.2588 (1.11.2 and 1.11.1) and 13.19.1.2199 (1.11), with the Forge Mod Loader in them. The hooks in `alloy/forge/Carts.java`, `Adds.java`, `ClientAdds.java`, `RecipeAdds.java` and `MapAdds.java` hold only what Forge adds to classes of the game.
- The packs for 1.10 to 1.10.2, 1.9.4, and 1.9 and 1.9.2 (`compat110`, `compat194`, `compat192`) use Forge 12.18.3.2511 (1.10.2 and 1.10.1), 12.18.0.2000 (1.10), 12.17.0.2317 (1.9.4) and 12.16.1.1887 (1.9 and 1.9.2).
- The pack for 1.8.9 (`compat189`) uses Forge 11.15.1.2318 (1.8.9): the API classes in `compat189/src/lgpl/java/net/minecraftforge` and what its patches add to the game, written as hook methods in `compat189/src/lgpl/java/alloy/forge/old` and `alloy/forge/ext`. Each file names its origin in its first lines.
- The pack for 1.8 (`compat18`) uses Forge 11.14.4.1577 (1.8, commit 11d237f5), with the Forge Mod Loader in it: the API classes in `compat18/src/lgpl/java/net/minecraftforge` and what its patches add to the game, written as hook methods in `compat18/src/lgpl/java/alloy/forge`. Each file names its origin in its first lines.
- `lgpl/hand/alloy/compat/hand/Places.java` and the mixins in `lgpl/hand/alloy/compat/mixin/places` of `pack119` and `pack120` are adapted from `ForgeHooks.onPlaceItemIntoWorld` (NeoForge: `CommonHooks`) and from the patches of `ItemStack` and `PersistentEntitySectionManager` of the Forge and NeoForge versions named above.
- The mixins in `lgpl/java/alloy/compat/mixin/hooks` of `pack113` to `pack118` are adapted from the patches of `PistonBlock` / `PistonBaseBlock`, `EntityType`, `LightningBoltEntity`, `PlayerEntity`, `KeyboardListener`, `Minecraft` (startAttack), `BambooBlock`, `ChorusFlowerBlock`, `TeleportCommand`, `EndermanEntity`, `ShulkerEntity`, `ScreenShotHelper` / `Screenshot`, `EntityZombie` / `ZombieEntity`, `EntityFishHook`, `World` (func_72866_a), `GuiBossOverlay` / `BossOverlayGui`, `SoundEngine`, `FirstPersonRenderer`, `FaceBakery`, `BlockModelRenderer`, `World` (func_72833_a), `AtlasTexture` / `TextureAtlas`, `PistonTileEntityRenderer` / `PistonHeadRenderer`, `CreateWorldScreen`, `EntityXPOrb` / `ExperienceOrbEntity`, `ItemRenderer` and `LevelStem` of the Forge versions named above.
- `lgpl/hand/alloy/compat/hand/TipColors.java` and the mixins in `lgpl/hand/alloy/compat/mixin/tips` of `pack120` are adapted from the patch of `GuiGraphics` (renderTooltipInternal) of the Forge and NeoForge versions named above.
- The mixins in `lgpl/hand/alloy/compat/mixin/hooks` of `pack120` are adapted from the patches of `PhantomSpawner`, `AlterGroundDecorator` and `Minecraft` (runTick) of the Forge and NeoForge versions named above.
- **NeoForge**, by the NeoForged project and contributors: https://github.com/neoforged/NeoForge
- Some pictures, models, English texts and tag lists of both are in `pack121/src/lgpl/v1/resources`, listed in `pack121/src/lgpl/v1/NOTICE-data.txt`. The step for 1.20.5 and 1.20.6 (`pack121/src/lgpl/v206`) uses NeoForge 20.6 and 20.5.21-beta and Forge 50.2; its two tag lists are named in `NOTICE-data.txt` there. The step for 1.21.2 and 1.21.3 (`pack121/src/lgpl/v3`) uses NeoForge 21.3 and Forge 53.1.
- **FancyModLoader**, by the NeoForged project and contributors, LGPL 2.1: https://github.com/neoforged/FancyModLoader (in `pack120/v1204n` and `pack120/v1202n`)
- The classes `EventHooks` and `ForgeEventFactory` for 26.x (`compat26/src/lgpl`) and for 1.21.9 to 1.21.11 (`pack121/src/lgpl/n11`) are those of NeoForge 26.1.2 and Forge 26.1.2, with the methods changed that Alloy sends to mods for both loaders.
- The interface `IClientMobEffectExtensions` of NeoForge for 26.x (`compat26/src/lgpl`) is that of NeoForge 26.1.2, with `extractHudIcon` in the form of NeoForge 26.2. On 1.20.5 and 1.20.6 the class `EventHooks` (`pack121/src/lgpl/v206`) also has 60 methods in the form of NeoForge 21.1.
- The classes `CommonHooks`, `ClientHooks`, `ForgeHooks`, `ForgeHooksClient` and `ForgeEventFactoryClient` for 26.x (`compat26/src/lgpl`) and for 1.20.5 to 1.21.11 (`pack121/src/lgpl`) hold Alloy's own methods first and then methods of NeoForge and Forge of the version named in the first line of each file, changed where Alloy sends the event to mods of both loaders.
- The interface `IClientMobEffectExtensions` of NeoForge for 1.21.11 (`pack121/src/lgpl/v11`) is that of NeoForge 1.21.11; the one of Forge for 1.21.9 and 1.21.10 (`pack121/src/lgpl/n10`) is that of Forge 1.21.10, with the method names of Forge 1.21.11 in `pack121/src/lgpl/n11`.

Whoever shares an Alloy jar has to offer the source of these parts too. Parts can be changed and built again with `./gradlew :core:dist`.

## Names files
The files in `third-party/names` come from **MCPConfig**, Copyright (c) 2018 Forge Development LLC: https://github.com/MinecraftForge/MCPConfig. Their license is in `third-party/names/LICENSE-MCPConfig.txt`. Files that Alloy changed or converted are marked as altered.

## Libraries, unmodified
- Mixin (SpongePowered, Fabric's version) and MixinExtras (LlamaLad7): MIT (`licenses/Mixin-LICENSE.txt`, `licenses/MixinExtras-LICENSE.txt`)
- ASM (INRIA, France Telecom): BSD, three clauses (`licenses/ASM-LICENSE.txt`)
- Night Config 3.8.3, and 3.6.4 in the packs for 1.20.6 and older (TheElectronWill): LGPL 3.0, https://github.com/TheElectronWill/night-config; its text is in `licenses/LGPL-3.0.txt` and `licenses/GPL-3.0.txt`
- Maven Artifact 3.9.9 (The Apache Software Foundation): Apache License 2.0 (`licenses/Apache-2.0.txt`, `licenses/Maven-Artifact-NOTICE.txt`)

Only on Minecraft 1.13.2 and 1.14.4, Alloy downloads **vecmath 1.5.2** (javax.vecmath, GPL 2 with the Classpath Exception) from Maven Central when it starts, because Forge mods of these versions use it. It is not inside the Alloy jar.

Alloy is not made or endorsed by the Forge, NeoForged or Fabric projects, or by Mojang.

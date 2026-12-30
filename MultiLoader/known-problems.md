# Known problems

State: 28 December 2026, for update 48. Newest Minecraft version first. The table of a version was made with build 40 unless it says something else; not every line was tried again since.

If a mod is not in this list, that does not mean it was tested. The tested mods are in the `MODS-TESTED` files.
Nobody has played with the mods by hand yet: "works" here means that the game started with the mod and ran in a world for some minutes.

How we know it:

- **Seen**: it happened in a real start of the game or a server.
- **Class check only**: a program compared the mod with the game. The game was not started, so you may notice nothing.
- **Read in the code**: we found the reason in the mod's or Alloy's files, but did not see it happen.

"Window" is the normal game. "Server" is a dedicated server. A mod's version is the one we looked at; if nothing is said about other versions, we did not try any.

## Mods with problems

### 26.4.1

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| ImmediatelyFast 1.18.0 for NeoForge | Alloy refuses to start and names the mod: it asks for exactly Minecraft 26.4 | The Fabric file of the same version ran | Seen; reason read in the mod's file |
| Reese's Sodium Options 2.2.9 for NeoForge | The same: it asks for exactly Minecraft 26.4 | The Fabric file of the same version ran | Seen; reason read in the mod's file |

### 26.4

No mod problem known, but no real mods were played on it (see the end).

### 26.3

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| None: Minecraft itself, 26.3 and newer | The game sometimes crashes while it starts | Start it from a launcher, which adds Minecraft's own Java options. Without them it crashes at times, also without Alloy | Seen on 26.3, in 2 of 4 starts without Alloy; newer versions not counted |

### 26.2

No mod problem known. See "Missing in Alloy itself".

### 26.1.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Serene Seasons 26.1.2.0.8 for Forge | The window hangs and then crashes; a server runs | Leave it out of the window. No other version was tried | Seen; the endless loop is in the mod, read in its code |
| Dynamic Crosshair 9.16 for NeoForge | The game does not start if AutoHud is missing, and the mod does not say that it needs it | Probably adding AutoHud (not tried). The Forge file ran | Seen |
| Controlify 4.1.0 for NeoForge | A server does not start | Leave it off the server, it is a mod for the window. Not tried in a window | Seen; reason read in its code |
| TslatEntityStatus 1.10 for Forge | A server does not start; the window works | Leave it off the server | Seen; reason read in its code |

### 26.1 and 26.1.1

No mod problem known, but no real mods were played on them (see the end).

### 1.21.11

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Unknown, in a set of 43 mods | One crash while leaving a world | Unknown. It did not happen again | Seen once; cause not found |

### 1.21.4 to 1.21.10

No mod problem known.

### 1.21.3

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Carry On 2.2.3.21 for Forge | A server does not start; the window works | Leave it off the server. No other version was tried | Seen; reason read in its code |
| Sodium 0.6.13 for NeoForge, with an NVIDIA card | A message in the log that the workaround for the NVIDIA driver did not apply | Nothing needed: the workaround is active, only the message is wrong | Message seen; reason read in the code |

### 1.21.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| AppleSkin 3.0.6 for Fabric (made for 1.21) | It fails: it uses something that Minecraft 1.21.2 no longer has | Leave it out. No other version was tried | Seen |
| AppleSkin 3.0.9 for NeoForge (made for 1.21.1) | It fails for the same reason | Leave it out. No other version was tried | Read in the code |
| Jade 16.0.1 for NeoForge | A server does not start; the window works | Leave it off the server. Jade 16.0.4 has this repaired, but is made for 1.21.3 | Seen; reason read in its code |

### 1.21 and 1.21.1

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Polytone | A warning in the log; one small part of the mod is off. The rest runs | Nothing needed | Seen |
| ImmediatelyFast 1.6.15 | The option `experimental_screen_batching` does nothing | Leave the option off | Read in the code |

### 1.20.6

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Fusion 1.3.18.1 for Forge | The game does not start: a part of Forge is missing in Alloy | Leave it out | Seen; missing part confirmed in Alloy's code |
| Fusion 1.3.18.1 for NeoForge | The window does not start; a server runs | Leave it out of the window | Seen |
| FallingTree 1.20.6.9 for Forge, together with Cloth Config | A server does not start; the window works | Take Cloth Config or FallingTree off the server | Seen; reason read in its code |
| Continuity 3.0.0 with Sodium 0.5.11 (Fabric) | The game crashes when a block falls whose look Continuity changed | Add Indium 1.0.34+mc1.20.1 | Seen, with and without Indium |

### 1.20.5

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Kotlin for Forge 5.0.2 for NeoForge | It does not fit this Minecraft version, so mods that need it cannot be used either | Nothing known. No other version was tried | From our test notes; how it was found is not written there |

### 1.20.4

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Forge mods together with NeoForge mods | Only one kind runs. Alloy takes the kind with more mods and names the others | Use mods for one of the two. Fabric mods go with both | Read in Alloy's code; it is meant to be so |

### 1.20.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Forge mods together with NeoForge mods | The same as on 1.20.4 | The same as on 1.20.4 | Read in Alloy's code; it is meant to be so |

### 1.20.1

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Cobblemon 1.5.2 for Forge | With Java 25 a server hangs while it starts | Use Java 17 or 21 | Seen |
| EMI 1.1.24 with JEI 15.75 | Errors in the log; recipes that other mods add through JEI may be missing in EMI | Use only one of the two (not tried as a cure) | Errors seen; missing recipes not checked |
| Create 6 with Sodium 0.5 (Fabric) | They cannot be used together: Create asks for Sodium 0.6 or newer | With the Forge files, Create 6.0.8 and Embeddium 0.3.31 ran together | Read in the mod's file; the Forge pair was seen |
| Embeddium for Fabric | Unknown. It uses inner parts of Fabric's own loader that Alloy does not have | The Forge file ran | Class check only |
| ModernFix for Fabric | Unknown, for the same reason | The Forge file (5.29) ran | Class check only |

### 1.19 to 1.19.4

No mod problem known that a player would notice.

### 1.18.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Supplementaries 1.5.18 for Forge | An early start of a server failed | Unknown | Seen with an old build; not checked again |
| Memory Leak Fix 1.1.5 for Forge and Fabric | Unknown: one of its changes finds no place in the game | Leave it out if the game does not start | Class check only |
| Wild Backport 1.2.4 for Forge | It probably does not work: the file is written with Fabric's names | Unknown | Class check only |
| Cherished Worlds 2.0.2 for Fabric | Unknown: it brings along a part of Fabric that was made for 1.18 | The Forge file ran | Class check only |
| ModernFix 5.18.0 for Fabric | Unknown: it uses inner parts of Fabric's own loader that Alloy does not have | The Forge file ran | Class check only |
| Carpet for Fabric, beside Forge mods | Its change to sticky pistons may do nothing or stop the game | Use it without Forge mods (not tried) | Class check only, with an old build; not checked again |

### 1.17.1

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Memory Leak Fix 1.1.5 for Forge | The game does not start | Leave it out | Seen; the file names something of a later Minecraft version, read in the mod |
| Sodium 0.3.4 (Fabric) beside Forge mods | Some blocks of Forge mods look wrong: blocks with two layers get only one, and special models may miss parts | Leave Sodium out if you see it | Seen with our test mod |
| Cherished Worlds 5.1.1.0 for Forge | Its button on the "add server" screen does nothing. The rest runs | Nothing yet | Read in the code; the mod itself was seen running |

### 1.16.5

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| InvMove 0.9.3 for Forge | Unknown: three of its changes do not fit | Leave it out if something goes wrong | Class check only |
| ModernFix 5.18.0 for Forge | Unknown: it uses four inner parts of Forge's own loader that Alloy does not have | Leave it out if the game does not start | Class check only |
| ModernFix for Fabric | Unknown: the same with Fabric's own loader | Leave it out if the game does not start | Class check only |

### 1.15.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Light Overlay for Forge | It cannot be used: it needs a newer Cloth Config than exists for 1.15.2 | Nothing | Read in the mod's file |

### 1.14.4

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Light Overlay 3.7.0 for Forge, together with Mouse Wheelie 1.13.0 for Fabric | Light Overlay fails: both need Cloth Config, but a different build of it | Use only one of the two | Seen |

### 1.13.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Scaling Health 2.0.4 | A server does not start; the window works | Leave it off the server. No other version was tried | Seen; reason read in its code |
| Global XP 1.4.3 | A server does not start; the window works | Leave it off the server. No other version was tried | Seen; reason read in its code |
| Biomes O' Plenty 8.0.0.164 | Errors in the log: some advancements name things that the mod does not have | Nothing needed, the mod runs | Seen; reason read in its files |
| Loyal Items | An error in the log: one of its functions uses an unknown command | Nothing needed, the mod runs | Seen; reason read in its files |

### 1.12.2

| Mod | What you see | What helps | How we know it |
|---|---|---|---|
| Async Logger 2.2.3 | The mod does nothing: it needs a newer logging library than the game has. The game runs on | Leave it out | Seen |
| SimpleHats 0.4.1 together with The Aether 1.5.4.1 | A server fails; the window works | Do not use both on a server | Seen |
| Distant Horizons | One error in the log while a server stops. The server stops normally | Nothing needed | Seen |

## Mods that would also fail on their own loader

We did not start any of these mods on the original loaders. So this is **read in the code**, not proven by a run. The faults are in the mods' own files:

- 26.4.1: ImmediatelyFast 1.18.0 and Reese's Sodium Options 2.2.9 for NeoForge (ask for exactly 26.4)
- 26.1.2: Serene Seasons 26.1.2.0.8 for Forge
- 1.21.3: Carry On 2.2.3.21 for Forge, on a server
- 1.21.2: both AppleSkin files, and Jade 16.0.1 for NeoForge on a server
- 1.20.6: FallingTree 1.20.6.9 for Forge with Cloth Config on a server; Continuity with Sodium but without Indium
- 1.17.1: the one button of Cherished Worlds
- 1.13.2: Scaling Health 2.0.4 and Global XP 1.4.3 on a server; the log errors of Biomes O' Plenty and Loyal Items

Only one case was really compared: Minecraft 26.3 also crashes at start without Alloy.

## Missing in Alloy itself

Unless a line says otherwise, these are read in Alloy's code or in our notes and were not seen as a fault in a game with real mods.

### All versions

- If you change a Forge or NeoForge settings file while the game runs, the game often does not notice. Restart the game to apply the change. Seen in tests on 1.16.5 and 1.18.2; the cause is in a library that Forge uses too.
- You cannot join a modded server with the normal NeoForge or Forge. Players need Alloy too.
- Starting from the real Minecraft Launcher was not tested, only with the same kind of start command.
- If the path of the game folder has letters that do not belong to your system's language, Java cannot start Minecraft. The installer warns you.
- Alloy does not download its own updates.
- A server should refuse a player whose mods add other values to the game's lists. This is written, but not tested.

### Minecraft versions without support

- Versions before 1.8 are not planned. Between 1.8 and 1.13.2 these are missing: 1.8.1 to 1.8.8, 1.9.1, 1.9.3, 1.13 and 1.13.1.
- 1.8 to 1.12.1 need a file with names that Alloy does not contain. It is downloaded from maven.minecraftforge.net while installing, or taken from your own copy.
- Only Fabric mods, no Forge mods: 1.14 to 1.14.3, 1.15, 1.15.1, 1.16 to 1.16.4, 1.17, 1.18, 1.18.1, 1.20 and 1.20.3.
- 1.20.5 and 1.21.2 have no Forge mods, because Forge never came out for them.

### 26.x

- NeoForge mods cannot add their own clouds, sky or weather.
- The server list does not show whether a server's mods fit yours.
- 26.2 and 26.3: effects of NeoForge mods that cut out parts of the picture (stencil) do not work.
- 26.4 and 26.4.1: dispensers do not handle fluid containers of mods, and special block sounds of mods are missing.

- 1.20.6 to 26.4.1: if a NeoForge or Forge mod changes how the player is drawn in the inventory, changes of some Fabric mods to the same drawing have no effect.

### 1.21.x and 1.20.6

- 1.21.4: 45 smaller parts of the loaders are missing.
- 1.21.1: with Sodium, a fluid whose mod names no picture at all shows the pink and black picture for missing ones.
- 1.20.6 to 1.21.1: mods cannot change the colors of tooltip boxes in the loaders' way.
- 1.20.6 to 1.21.1: single see-through faces of a mod's block model can look solid.
- 1.20.6: Forge's own way of building block models is missing (see Fusion).

### 1.20.1, 1.20.2 and 1.20.4

- A creature of a mod that shoots with a bow but does not count as a monster can crash the game. 1.20.6 to 1.21.11 were not checked for this.
- About 50 to 60 small changes of the loaders are missing in each version. On 1.20.1 this touches some spawn rules of phantoms, village sieges and skeleton traps, vines, pitcher crops and armor trims of mods.
- 1.20.1: mods are not told about screenshots, and some changes by Fabric mods do nothing when Forge mods are there too.
- 1.20.2 and 1.20.4: Forge's stand-in player for machines is missing. Forge removed it there too.

### 1.16.5 to 1.19.4

- Small changes of Forge that are missing: 32 on 1.19.4, 62 on 1.19.2, 64 on 1.18.2, 57 on 1.17.1.
- 1.16.5: a skeleton with a mod's bow is not drawn aiming, and the line of a mod's fishing rod can start at the wrong hand.
- 1.16.5: Fabric mods cannot change the armor pictures of some Forge mods.

### 1.14.4 and 1.15.2

- 94 small changes of Forge are missing on 1.14.4 and 92 on 1.15.2.
- What you may notice: no "Mods" button of Forge, no search in a mod's own creative tab, and limits for mods' blocks and items with fire, beacons and brewing.
- Forge's changed recipes and loot tables are missing, so items of mods do not always count as wood, stone and so on in the game's own recipes.
- Trees of the game do not always ask mods' blocks whether they can grow there; on 1.14.4 this also goes for snow.
- 1.14.4: light and horizon of mods' dimensions can look wrong.

### 1.13.2

- 128 small changes of Forge are missing.

### 1.12.2

- Horse armor of mods has no picture of its own, and villagers do not plant seeds of mods.
- Tools of mods cannot turn some of the game's own blocks.
- Some special drawing methods of mods are not supported.
- Updates up to 47 (the closing also on 1.13.2), 1.11 to 1.12.2: what mods kept for the Nether, the End or a dimension of their own was not saved, and things built just before closing the game inside a world could be lost. What was not written then cannot be brought back. Seen in tests.

## Versions never played with real mods

- **26.1, 26.1.1 and 26.4**: only Alloy's own test mods ran, on a server and in a window.
- **1.21.9 with NeoForge or Forge mods**: only Alloy's own test mods. Real NeoForge and Forge mods ran on 1.21.10 and 1.21.11, with an older build.
- **Fabric on 1.14 to 1.21.11**: every version was started with a few real Fabric mods, with an older build from 22 December.
- Most real mods were last run with an older build than the next one.
- Mods that need an account, Discord or a microphone, that update themselves or that send data were not started on purpose.

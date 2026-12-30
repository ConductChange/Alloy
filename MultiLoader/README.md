# MultiLoader

One mod loader for Fabric, NeoForge and Forge mods. One jar covers all these Minecraft versions; each start uses one of them.

| Minecraft | Fabric mods | NeoForge mods | Forge mods |
|---|---|---|---|
| 26.1 to 26.4.1 | yes | yes | yes |
| 1.21.3 to 1.21.11, 1.21, 1.21.1, 1.20.6 | yes | yes | yes |
| 1.21.2, 1.20.5 | yes | yes | no, Forge never came out for them |
| 1.20.2, 1.20.4 | yes | yes, not together with Forge mods | yes, not together with NeoForge mods |
| 1.14.4, 1.15.2, 1.16.5, 1.17.1, 1.18.2, 1.19 to 1.19.4, 1.20.1 | yes | - | yes |
| the other versions from 1.14 to 1.20.3 | yes | - | not yet |
| 1.8, 1.8.9, 1.9, 1.9.2, 1.9.4, 1.10 to 1.12.2, 1.13.2 | - | - | yes |

Not every mod works. See the [known problems](known-problems.md).

## Install

- **With the Alloy Launcher:** make a new instance and pick MultiLoader.
- **With the Minecraft Launcher:** open the [jar](https://github.com/ConductChange/Alloy/releases/download/multiloader-49.1/alloy-multiloader-49.1.jar), pick a version, press Install.
- **Server:** `java -jar alloy-multiloader-49.1.jar install-server --mc 1.21.1 --dir FOLDER`

| Minecraft | Java |
|---|---|
| 26.1 and newer | 25 |
| 1.20.5 to 1.21.11 | 21 |
| 1.13.2 to 1.20.4 | 17 |
| 1.12.2 and older | 8 to play or run a server, 17 or newer to install |

Installing for 1.8 to 1.12.1 downloads one small file with names of the game's parts from Forge's server.

## Licenses

Alloy's own code is [All Rights Reserved](LICENSE): use it, run servers with it, put the unchanged file in mod packs. The parts from Forge and NeoForge are LGPL 2.1, and their source is in the file `alloy-multiloader-...-lgpl-source.zip` of every release. All parts by others are named in [CREDITS.md](CREDITS.md).

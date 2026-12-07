# Aika Online - legacy Delphi server

Legacy Delphi sources for an Aika Online server: the game server, an account
creator and the data files they load.

## Layout

- `GameServer.dpr` - game server
- `CriarAcc.dpr` - account creator
- `Main.pas` / `Main.dfm` - main form
- `Connection/`, `Mob/`, `PacketHandlers/`, `Functions/` - Delphi units
- `NPCs/` - NPC definition files
- `Data/` - packet definitions
- `ItemList.bin`, `NPCGener.txt`, `SkillData.csv`, `itemlists.csv`, `teleports.csv` - server data
- `SL.bin` - client server-list file
- `SL_Editor.exe` - third-party server-list editor

## Build

Open `GameServer.dproj` or `CriarAcc.dproj` in RAD Studio.

## License

GNU General Public License v3.0 - see [LICENSE](LICENSE).

## Caution

`SL_Editor.exe` is a third-party binary. Read `CAUTION - USE SANDBOX.txt`
before running it.

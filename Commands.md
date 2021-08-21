_This page is a Work in Progress (WIP)_

VarLight has 8 built-in commands, their usage and behaviour is documented here.  
All commands have full Tab-completion

## Clear Command

### **WARNING, THIS COMMAND'S INFORMATION IS OUTDATED**

~~Required Permission Node: `varlight.admin.clear`~~

~~The `/varlight clear` command allows you to clear all custom light sources in a specified [Chunk](https://minecraft.gamepedia.com/Chunk) or [Region](https://minecraft.gamepedia.com/Region_file_format).  
You can calculate the Chunk or Region coordinates of a Block using [Dinnerbone's Coordinate Tools](https://dinnerbone.com/minecraft/tools/coordinates/).~~

~~Because Removing Custom Light sources is a destructive Operation, you will be prompted to confirm the Action.~~

~~### Chunk Mode~~

~~Syntax: `/varlight clear chunk [<chunkX>] <chunkZ>`~~


~~Examples:~~
- ~~`/varlight clear chunk`: Removes all Light sources in your Current Chunk~~
- ~~`/varlight clear chunk 0 0`: Removes all Light sources in Chunk 0, 0~~

~~### Region Mode~~

~~Syntax: `/varlight clear region [<regionX>] <regionZ>`~~


~~Examples:~~
 - ~~`/varlight clear region`: Removes all Light sources in your current Region~~
 - ~~`/varlight clear region -1 0`: Removes all Light sources in Region -1, 0 (Containing all Blocks from -512, 0, 0 to -1, 255, 511)~~

## Debug Command

Required Permission Node: `varlight.admin.debug`  

The `/varlight debug` command allows you to List custom Light sources as well as using the [VarLight Debug Stick](https://github.com/flori-schwa/VarLight/wiki/VarLight-Debug-Stick).

### Debug Stick

Simply run `/varlight debug stick` and a [VarLight Debug Stick](https://github.com/flori-schwa/VarLight/wiki/VarLight-Debug-Stick) will be added to your inventory.

### Listing Custom Light Sources

Much like the [Clear Command](https://github.com/flori-schwa/VarLight/wiki/Commands#clear-command) command, the `/varlight debug list` command has two modes: Chunk and Region.  

The result of this command can be quite large, so the resulting list is split into several pages of size 10.

Usages:
 - `/varlight debug list chunk [<chunkX>] <chunkZ> [<page>]`
 - `/varlight debug list region [<regionX>] <regionZ> [<page>]`

Examples:
 - `/varlight debug list chunk`: Lists all Light sources in your current Chunk.
 - `/varlight debug list chunk 0 1`. Lists all Light sources in Chunk 0, 1
 - `/varlight debug list chunk 1 0 4`: Shows page 4 of all Light sources contained in Chunk 1, 0
 - `/varlight debug list region`: Lists all Light sources in your current Region.
 - `/varlight debug list region -1 -1`. Lists all Light sources in Region -1, -1
 - `/varlight debug list region 0 0 2`: Shows page 2 of all Light sources contained in Region 0, 0

## Fill command

Required Permission Node: `varlight.admin.fill`  

The `/varlight fill` command allows you to fill areas with custom Light sources.

### Explicit Mode

Syntax: `/varlight fill <position 1> <position 2> <light level> [exclude|include] <filters...>`  

In explicit mode, the targeted region is explicitly specified in the command arguments, The `position 1` and `position 2` arguments support both [Relative Coordinates](https://minecraft.gamepedia.com/Commands#Relative_world_coordinates:_Tilde_notation) (e.g. `~100 80 ~-20`) and [Caret Notation](https://minecraft.gamepedia.com/Commands#Caret_notation) (e.g. `^0 ^3 ^5`)

### WorldEdit integration

Syntax: `/varlight fill <light level> [exclude|include] <filters...>`  

If [WorldEdit](https://dev.bukkit.org/projects/worldedit) is installed, you can specify the affected area using the WorldEdit Tool (aka Wooden Axe)

### Filters

You can specify include and exclude filters to the fill command.  

 - The fill command will only attempt to update blocks specified in the include filter.  
 - The fill command will ignore any blocks specified in the exclude filter.

### Examples

 - `/varlight fill ~ ~ ~ ~10 ~10 ~10 15`: Attempts to create a custom light source with light level 15 at every position inside a 10x10x10 area with its origin at Your current position
 - `/varlight fill ~ ~ ~ ~10 ~10 ~10 15 include minecraft:stone minecraft:andesite`: Like above, but only including Stone and Andesite Blocks
 - `/varlight fill ~ ~ ~ ~10 ~10 ~10 15 exclude minecraft:dirt`: Like above, but ignoring any Dirt Blocks
 - `/varlight fill 15`: Attempts to create a custom light with light level 15 at every position inside your current WorldEdit region
 - `/varlight fill 15 include minecraft:grass_block`: Like above, but only including Grass Blocks
 - `/varlight fill 15 exclude minecraft:gravel minecraft:sand`: Like above, but ignoring Gravel and Sand blocks

## Give Command

(WIP)

## Help Command

(WIP)

## Save Command

(WIP)

## Stepsize Command

(WIP)

## Update Command

(WIP)
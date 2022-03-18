## Help Command

Syntax: `/varlight help <sub command>`

The `/varlight help` command can be used to view the Syntax and description of a sub-command in-game.

# Player Commands

These commands provide non-administrative functionality. Give `varlight.player.*` permissions to provide access to these commands.

## Stepsize Command

Required permission node: `varlight.player.stepsize`
Syntax: `/varlight stepsize [amount]`

When using the Light Update Item, the custom light level of the light source will be adjusted by the value set in this command (default: `1`).

Syntax:
 - `/varlight stepsize 5`: Set your current stepsize to 5
 - `/varlight stepsize`: Read out your current stepsize

# Admin Commands

These commands can be used to modify custom light sources in the worlds they are used in. Give `varlight.admin.*` permissions to provide access to these commands.

## Clear Command

Required permission node: `varlight.admin.modify`

The `/varlight clear` command allows you to remove all custom light sources in a specified area. 
Because removing custom light sources is a destructive operation, you will be prompted to confirm the deletion.

Syntax:
 - Explicit mode: `/varlight clear <pos 1> <pos 2>`
    - Clear custom light sources in an explicitly specified area.
 - Implicit mode: `/varlight clear` (only when WorldEdit is installed)
    - Clear custom light sources in you current WorldEdit selection.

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

Required Permission Node: `varlight.admin.modify`  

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

Required permission node: `varlight.admin.give`

Syntax: `/varlight give <target> <block> <light level> [amount]`

The `/varlight give` command functions much like the vanilla `/give` command, except it can only be used on blocks and will give the target player "glowing" blocks. When placed, these blocks will automatically be turned into a custom light source.

## Save Command

Required permission node: `varlight.admin.save`

Syntax: `/varlight save [all|<world name>]`

The `/varlight save` command can be used to immediately save all custom light sources in your current world, a specified world or all worlds.

Examples:
 - `/varlight save`: Saves all custom light sources in your current world.
 - `/varlight save world`: Saves all custom light sources in world 'world'.
 - `/varlight save all`: Saves all custom light sources in all worlds where VarLight is active.

## Update Command

Required permission node: `varlight.admin.modify.single`

Syntax: `/varlight update <position> <light level> [world]`

The `/varlight update` command may be used to update the custom light level of a single block.

## Config command

Required permission node: `varlight.admin.config`

Syntax: `/varlight config reload|<key> ...`

The `/varlight config` command allows you to read out and modify most VarLight configuration entries.
Refer to the [VarLight configuration Wiki](https://github.com/flori-schwa/VarLight/wiki/VarLight-Configuration-File) for more information about each configuration key.
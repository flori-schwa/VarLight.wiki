## Light Update Item (LUI)

Configuration Key: `lui`

Accepts: Namespaced Keys for most Items, some Items (especially blocks that can be placed) are not allowed.

Default value: `glowstone_dust`

Description: Allows you to customize which Item should be used to update Custom Light sources

## Consume LUI

Configuration Key: `consume-lui`

Accepts: Boolean value (`true` or `false`)

Default value: `true`

Description: When disabled, your LUI will not be consumed while using the item (even in survival mode), Disables dropping LUI if `reclaim` is set to `true` to prevent Easy Duping.

## Autosave

Configuration Key: `autosave`

Accepts: Any Integer

Default value: `-1`

Description:

- A value **greater than 0** will automatically save custom light sources every `n` minutes (Where `n` is the value of the configuration option)
- A value **equal to 0** will disable autosave. You must save any changes made to custom light sources manually.
- A value **less than 0** (default) will automatically save custom light sources for a world as soon as that worlds gets saved (either automatically by Minecraft or using `/save-all`)

## Permission Check

Configuration Key: `check-permission`

Accepts: Boolean value (`true` or `false`)

Default value: `false`

Description: When set to true, the plugin will check for permissions when performing certain actions:
 - `varlight.use.item` permission when right or left-clicking blocks with the specified Light Update Item
 - `varlight.use.reclaim` if `reclaim` is enabled (set to `true`) and a player breaks a custom light source block
 - `varlight.use.reclaim` if a player places a glowing block (regardless whether or not `reclaim` is enabled)

## Whitelist and Blacklist

Configuration Keys: `whitelist` and `blacklist`

Accepts: List of Strings

Default value: `[]` (Empty)

Description: Allows you to control in which worlds VarLight will be enabled. The final list of "allowed worlds" is calculcated as follows:

- Take a list of all Worlds.
- If the whitelist is not empty, only keep the worlds on the whitelist.
- Remove all worlds in the blacklist from the list.

## Stepsize Gamemodes

Configuration Keys: `stepsize.gamemodes.creative`, `stepsize.gamemodes.survival` and `stepsize.gamemodes.adventure`

Accepts: Boolean value (`true` or `false`)

Default Values:
```yaml
stepsize:
  gamemodes:
    creative: true
    survival: false
    adventure: false
```

Descriptions: Controls, in which Gamemodes the /varlight stepsize settings will be effective.

## Reclaim

Configuration Key: `reclaim`

Accepts: Boolean value (`true` or `false`)

Description: Controls, whether or not the LUI-reclaim functionality should be enabled:

- When a Custom Light source is broken using a Silk Touch tool, a glowing version of that block is dropped.
- When a Custom Light source is broken without a tool or a tool with Fortune, some of your LUI is dropped.

## Debug and Verbose Logging

Configuration Keys: `logger.verbose` and `logger.debug`

Accepts: Boolean value (`true` or `false`)

Description: Controls, if debug and/or verbose logging should be enabled

- Verbose logging (for now) logs when Custom Light sources are saved.
- Debug logging is currently unused.

## Update Checking

Configuration Keys: `check-update`

Accepts: Boolean value (`true` or `false`)

Description: If set to true, the plugin will check if a newer version of VarLight is available at Server startup.

## Experimental Blocks

Configuration Keys: `experimental-blocks`

Accepts: Boolean value (`true` or `false`)

Description: If set to true, more blocks will be allowed to be turned into Custom Light sources. Most of those Blocks are containers, that require you to shift-click with your LUI in order to modify Light values instead of opening the container. The name "experimental" is unfitting and will be renamed in the future.

## Max Bulk Task Chunks

Configuration Key: `bulk.max-chunks`

Default value: `25`

Description: Allows you to specify the maximum amount of chunks that can be affected by a single `/varlight fill` or `/varlight clear` operation. A value less than or equal to 0 will default to `1`.

# Debug Config Settings

Configuration Entries in this Section should rarely be used and will likely be removed. (You can consider these deprecated)

## NLS Deflated

Configuration Key: `nls-deflated`

Accepts: Boolean value (`true` or `false`)

Default Value: `true`

Description: The Plugin uses a File format I named "NLS" to store Custom Light sources in a Nibble-Array (Similar to Mojang). If enabled, those Files will be compressed using GZIP to save storage space. Only useful for debugging.

Deprecation Reason: No reason to not store this data compressed. If you want to HexEdit NLS Files (for whatever reason), 7-Zip can be used to de-compress the file.
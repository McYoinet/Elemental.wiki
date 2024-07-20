## Modules

Elemental's features are divided into modules that can be enabled or disabled in the configuration file `modules.yml`. If a module is disabled, its related commands and events won't be registered and as such, it is important to remember to restart the server after making a change in the `modules.yml` file.

As of right now, there are five modules:
- **Core:** This module can not be disabled. It loads basic functionalities of the plugin.
- **Player control:** Features related to the manipulation of player's data.
- **Server control:** Features related to displaying server information. 
- **Spawn:** Features related to the spawn location and actions to be performed when a player joins or quits the server.
- **Teleport:** Features related to teleportation of players.

You can use any **PlaceholderAPI** variable in any part of the plugin.

## Core module

**Note:** This module can not be disabled.

This module loads the basic plugin's commands, and stores in its configuration file generic messages used across the whole plugin. You can customize the messages of this module in the `core.yml` file.

### Commands

| Command | Permission node | Description |
| ------- | --------------- | ----------- |
| `/elemental` | `elemental.plugininfo` | Shows general information about the plugin. |
| `/elemental help` | `elemental.help` | Shows a message with a list of the subcommands of the `/elemental` command. |
| `/elemental pathtest <file> <path>` | `elemental.pathtest` | Displays the contents of the specified path in the selected file. The path must be in valid YAML notation. This is meant to test messages without actually doing the required action for the message to be displayed. |
| `/elemental reload` | `elemental.reload` | Reloads the configuration files of the plugin. Reloading the configuration files won't update the module configuration, you'll need to restart your server if you've enabled or disabled a module. |

## Player control

Features related to the manipulation of player's data. You can customize the messages of this module in the `player_control.yml` file.

### Commands

| Command | Permission node | Description |
| ------- | --------------- | ----------- |
| `/gamemode <gamemode> [player]` | `elemental.gamemode` `elemental.gamemode.others` | Changes the gamemode of a player. |
| `/elemental help` | `elemental.help` | Shows a message with a list of the subcommands of the `/elemental` command. |
| `/elemental pathtest <file> <path>` | `elemental.pathtest` | Displays the contents of the specified path in the selected file. The path must be in valid YAML notation. This is meant to test messages without actually doing the required action for the message to be displayed. |
| `/elemental reload` | `elemental.reload` | Reloads the configuration files of the plugin. Reloading the configuration files won't update the module configuration, you'll need to restart your server if you've enabled or disabled a module. |
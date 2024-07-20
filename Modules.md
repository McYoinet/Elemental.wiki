## Core module

**Note:** This module can not be disabled.

This module loads the basic plugin's commands, and stores in its configuration file generic messages used across the whole plugin.

### Commands

| Command | Permission node | Description |
| ------- | --------------- | ----------- |
| `/elemental` | `elemental.plugininfo` | Shows general information about the plugin. |
| `/elemental help` | `elemental.help` | Shows a message with a list of the subcommands of the `/elemental` command. |
| `/elemental pathtest <file> <path>` | `elemental.pathtest` | Displays the contents of the specified path in the selected file. The path must be in valid YAML notation. This is meant to test messages without actually doing the required action for the message to be displayed. |
| `/elemental reload` | `elemental.reload` | Reloads the configuration files of the plugin. Reloading the configuration files won't update the module configuration, you'll need to restart your server if you've enabled or disabled a module. |

### Configuration
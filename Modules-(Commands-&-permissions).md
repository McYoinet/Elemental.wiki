Elemental's features are divided into modules that can be enabled or disabled in the configuration file `modules.yml`. If a module is disabled, its related commands and events won't be registered and as such, it is important to remember to restart the server after making a change in the `modules.yml` file.

As of right now, there are five modules:
- **Core:** This module can not be disabled. It loads basic functionalities of the plugin.
- **Player control:** Features related to the manipulation of player's data.
- **Server control:** Features related to displaying server information. 
- **Spawn:** Features related to the spawn location and actions to be performed when a player joins or quits the server.
- **Teleport:** Features related to teleportation of players.

You can use any **PlaceholderAPI** variable in any part of the plugin.

## Permission nomenclature

Before continuing, it could be useful to read this little section about how permissions work. Elemental handles permissions like the vast majority of other plugins, following the general structure of `elemental.<permission>.<specification>`.

- The first part, `elemental`, is always the same in every permission node of Elemental. It is the general prefix to indicate a permission belongs to this plugin.
- The second part, `<permission>` is the general permission and it represents what the permission node is used for. It grants general access to its related command or action.
- The third part, `<specification>` represents a specific use case for the permission node, a "subpermission". It's important to remember that a player has to have the general permission in order to use the specific subpermission. For example, if a player has the permission `elemental.nickname.set.self` but doesn't have the `elemental.nickname` permission, they won't be able to execute any nickname related commands at all.

You'll find that many of Elemental's permission nodes end with `.others`. This means that, unless they have the `elemental.<permission>.others` permission, they won't be able to execute the permission's related commands against other players.

Finally, Elemental supports wildcard permissions such as `elemental.*` to grant total access to all features or to certain permissions that can have various subpermissions.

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
| `/lastdeath [player]` | `elemental.lastdeath` `elemental.lastdeath.others` | Shows the last death location of a player. |
| `/getpos [player]` | `elemental.getpos` `elemental.getpos.others` `elemental.getpos.bypass` `elemental.getpos.ignorebypass` | Shows the current coordinates of a player. Players' location with the `elemental.getpos.bypass` permission will not be shown, only those with the permission `elemental.getpos.ignorebypass` will be able to see it. |
| `/clearinventory [player]` | `elemental.clearinventory` `elemental.clearinventory.others` | Deletes the inventory of a player. |
| `/feed [player]` | `elemental.feed` `elemental.feed.others` | Sets the food level of a player to the maximum. |
| `/heal [player]` | `elemental.heal` `elemental.heal.others` | Sets the health level of a player to the maximum. |
| `/fly [player]` | `elemental.fly` `elemental.fly.others` | Toggles the flight mode of a player. |
| `/god [player]` | `elemental.god` `elemental.god.others` | Toggles the invulnerability of a player to damage and hostile mobs. |
| `/speed <amount> [player]` | `elemental.speed` `elemental.speed.others` | Changes the speed of a player (default for walking is `2` and for flying is `1}`. |
| `/xp <action> <amount> [player]` | `elemental.xp` `elemental.xp.others` | Changes the experience level of a player. List of actions: `add`, `set`, `remove` |
| `/playerinfo [player]` | `elemental.playerinfo` | Shows information about a player. As every other message, this supports **PlaceholderAPI's** placeholders. |
| `/nick <action> [player/nickname] [player/nickname]` | `elemental.nickname` `elemental.nickname.set.self` `elemental.nickname.get.self` `elemental.nickname.get.others` `elemental.nickname.set.others` `elemental.nickname.get.list` | Changes the display-name (nickname) of a player. List of actions: `set`, `get`, `clear`, `list`. Using the `get` you can get both the nickname of a player through their real name, or the real name of a player through their nickname. Use the `list` option alone to see a list of players using a nickname. |

## Server control

Features related to displaying server information. You can customize the messages of this module in the `server_control.yml` file.

### Commands

| Command | Permission node | Description |
| ------- | --------------- | ----------- |
| `/broadcast <message>` | `elemental.broadcast` | Broadcasts a message for the whole server. |
| `/list [page]` | `elemental.list` | Gets a list of the online players. |

## Spawn

Features related to the spawn location and actions to be performed when a player joins or quits the server. You can customize the messages of this module in the `spawn.yml` file.

### Commands

| Command | Permission node | Description |
| ------- | --------------- | ----------- |
| `/spawn` | `elemental.spawn` | Teleports a player to the defined spawn point. |
| `/setspawn [coordinates] [world]` | `elemental.setspawn` | Sets the spawn point of the server. If no coordinates and world are provided, it'll be set on the player's current location. |

### Configuration
- Use the `spawn_module.spawn.force_on_join` configuration option to toggle whether a player should be automatically teleported to the spawn point when they join the server (value `true`), or if they should stay at their last location before quitting (value `false`).
- The options `yaw` and `pitch` in the section `spawn_module.spawn.location` determine the angle of view of the player when teleporting to the spawn point. You can leave them both at 0 if you wish to have the view angle centered.

## Teleport
Features related to teleportation of players. You can customize the messages of this module in the `teleport.yml` file.

### Commands

| Command | Permission node | Description |
| ------- | --------------- | ----------- |
| `/tp <player / target> [target]` | `elemental.teleport` `elemental.teleport.others` | Teleports a player to the desired target, be it another player or a set of coordinates. |
| `/rtp [player]` | `elemental.teleport.random` | Teleports a player to another random player. There must be at least 3 online players for this command to be usable. |
| `/tpa <action> <player>` | `elemental.teleport.request` | Manages teleportation requests. List of actions: `send`, `accept`, `deny`, `cancel` |
| `/back` | `elemental.teleport.back` | Teleports the player to their last death location. |
| `/world <world>` | `elemental.teleport.random` | Teleports the player to the specified world. |
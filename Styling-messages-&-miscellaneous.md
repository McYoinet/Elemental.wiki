## Styling messages

Elemental uses [MiniMessage](https://docs.advntr.dev/minimessage/) to style its messages. You can find the full [guide for format](https://docs.advntr.dev/minimessage/format.html) in the official Adventure API website.

The following table contains a list of tags and their legacy code for those who haven't used MiniMessage's format before.

| MiniMessage tag | Legacy code |
| --------------- | ----------- |
| `<black>` | `&0` |
| `<dark_blue>` | `&1` |
| `<dark_green>` | `&2` |
| `<dark_aqua>` | `&3` |
| `<dark_red>` | `&4` |
| `<dark_purple>` | `&5` |
| `<gold>` | `&6` |
| `<grey>` | `&7` |
| `<dark_grey>` | `&8` |
| `<blue>` | `&9` |
| `<green>` | `&a` |
| `<aqua>` | `&b` |
| `<red>` | `&c` |
| `<light_purple>` | `&d` |
| `<yellow>` | `&e` |
| `<white>` | `&f` |
| `<bold>` | `&l` |
| `<i>` | `&i` |
| `<u>` | `&n` |
| `<st>` | `&m` |
| `<obf>` | `&k` |
| `<reset>` | `&r` |

There are also new tags that don't correlate with any legacy code. The most basic are the following.

| MiniMessage tag | Description |
| --------------- | ----------- |
| `<#FFFFFF>` | Usage of hexadecimal color codes in text. |
| `<rainbow:starting color>` | Creates a text with a rainbow color effect. |
| `<gradient:starting color:ending color>` | Creates a gradient color effect. |

MiniMessage also supports a ton of other features like executing actions on certain events, such as click or hover. Check their guide for format to see its full capabilities.

## Using sounds

You can get a list of the Minecraft sounds and sound sources in this [page](https://www.digminecraft.com/lists/sound_list_pc.php). Remember, it's very important that you set correctly both the sound source (like `BLOCK`) and the sound name (like `block.note_block.pling`) in the configuration sections that require it. If any of those are missing, Elemental won't play the sound correctly or will throw an error in the console.
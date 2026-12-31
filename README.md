# UltiHome

**This module is no longer maintained. [UltiEssentials](https://github.com/UltiKits/UltiEssentials) replaces it.**

UltiEssentials already covers setting, deleting, listing and teleporting to homes, home limits and the teleport warmup. UltiHome never had a public release, targets an old UltiTools-API version and will not be updated. This repository is archived for reference.

Do not install both modules. Both register `/home`.

## Commands

| UltiHome | UltiEssentials | Permission in UltiEssentials |
|---|---|---|
| `/home create <name>` | `/sethome [name]` | `ultiessentials.sethome` |
| `/home del <name>` | `/delhome <name>` | `ultiessentials.delhome` |
| `/home tp <name>` | `/home [name]` | `ultiessentials.home` |
| `/home list` | `/homes` | `ultiessentials.homes` |

Setting a home with a name you already use moves that home in UltiEssentials. UltiHome refused it.

`/homes` lists homes in chat in UltiEssentials 4.0.2 and earlier. Later releases open a dialog where players select a home to teleport.

## Limits and warmup

| UltiHome | UltiEssentials |
|---|---|
| `home_normal` | `features.home.default-max-homes` |
| `home_pro` with `ultikits.tools.level1` | `ultiessentials.home.max.<number>` |
| `home_ultimate` with `ultikits.tools.level2` | `ultiessentials.home.max.<number>` |
| `ultikits.tools.admin` (no limit) | `ultiessentials.home.unlimited` |
| `home_tpwait` | `features.home.teleport-warmup` |

`ultiessentials.home.max.<number>` accepts 1 to 100. The highest number a player holds applies.

## Existing homes

Homes saved by UltiHome are not migrated. Players need to set them again with `/sethome <name>`. Back up the UltiHome data before removing the module if you want to look up the old locations.

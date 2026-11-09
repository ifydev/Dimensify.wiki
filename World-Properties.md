# World properties

```text
/dimensify modify <world> <property> <value>
/dimensify info <world>
/dimensify gamerule <world> <rule> [value]
```

Changing properties and game rules requires `dimensify.dimension.modify`; `info` requires `dimensify.dimension.info`. Players also need `dimensify.command.base`, unless they have `dimensify.admin`.

Changes are saved in `worlds.yml` and applied to loaded worlds. Settings for unloaded worlds apply when those worlds load.

| Property | Values |
| --- | --- |
| `alias` | Display name; `go` and `send` also accept it |
| `gamemode` | `survival`, `creative`, `adventure`, `spectator` |
| `difficulty` | `peaceful`, `easy`, `normal`, `hard` |
| `pvp` | `true` or `false` |
| `monsters`, `animals` | `true` or `false` |
| `time` | `normal`, or a fixed value from `0` to `23999` |
| `weather` | `normal`, `clear`, `rain`, `thunder` |
| `allow-flight` | `true` or `false`; creative/spectator flight remains available |
| `player-limit` | Maximum players; `0` means unlimited |
| `autoload` | `true` or `false` |
| `respawn-world` | Registered destination world |
| `bed-respawn`, `anchor-respawn` | `true` or `false`; both default to true |
| `inventory-group` | Group name; defaults to the world name |
| `border-size` | Border diameter, from `1` to `29999984` |
| `border-x`, `border-z` | Border center coordinates, within ±29999984 |
| `coordinate-scale` | Portal scale, from `0.001` to `1000` |
| `nether-portals`, `end-portals` | `true` or `false`; both default to true |

## Gameplay

```text
/dimensify modify survival gamemode survival
/dimensify modify creative gamemode creative
/dimensify modify creative pvp false
/dimensify modify lobby difficulty peaceful
/dimensify modify lobby monsters false
/dimensify modify lobby animals false
/dimensify modify lobby player-limit 30
```

Gamemode is applied where configured. Set it on each world that should enforce one. Spawn flags affect spawning rather than removing mobs already in the world. Player limits apply to entry; changing a limit does not evict existing players.

## Time, weather and borders

```text
/dimensify modify lobby time 6000
/dimensify modify lobby weather clear
/dimensify modify survival time normal
/dimensify modify survival weather normal
/dimensify modify survival border-size 10000
/dimensify modify survival border-x 0
/dimensify modify survival border-z 0
```

Time and weather locks are reapplied every second while the world is loaded. `normal` stops forcing the selected value and returns control to normal world behavior and game rules.

## Aliases and game rules

```text
/dimensify modify lobby alias Main Lobby
/dimensify go Main Lobby
/dimensify gamerule survival keep_inventory true
/dimensify gamerule survival keep_inventory
```

Aliases must be unique against other world names and aliases. Multi-word aliases work with `go` and `send`; use canonical world names in other commands.

Boolean and integer game rules are supported. Current rule names appear in tab completion; older camel-case names are normalized to underscores where possible.

See [[Travel and Respawning|Travel-and-Respawning]], [[Inventory Groups|Inventory-Groups]] and [[Portals and Dimension Links|Portals-and-Dimension-Links]] for the remaining properties.

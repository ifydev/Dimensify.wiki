# Command permissions

Commands below start with `/dimensify`; `/dim` is an alias. Players need `dimensify.command.base` plus the listed permission, or `dimensify.admin`.

`dimensify.admin` defaults to operators and grants all management-command access, including the base permission. It does not bypass [[world entry restrictions|World-Access]].

| Command | Permission |
| --- | --- |
| `help [page]` | `dimensify.command.base` |
| `create <type> <world> [options...]` | `dimensify.dimension.create` |
| `generators` | `dimensify.dimension.create` |
| `import <world> <environment> [generator]` | `dimensify.dimension.import` |
| `load <world>` | `dimensify.dimension.load` |
| `unload <world> [save=true\|false]` | `dimensify.dimension.unload` |
| `remove <world>` | `dimensify.dimension.remove` |
| `delete <world>` | `dimensify.dimension.delete` |
| `clone <world> <new-world>` | `dimensify.dimension.clone` |
| `regen <world> [seed=...]` | `dimensify.dimension.regen` |
| `confirm` | Base permission and the pending operation's permission |
| `list` | `dimensify.list.dimensions` |
| `info <world>` | `dimensify.dimension.info` |
| `modify <world> <property> <value>` | `dimensify.dimension.modify` |
| `gamerule <world> <rule> [value]` | `dimensify.dimension.modify` |
| `go <world\|@anchor>` | `dimensify.go` |
| `send <player> <world\|@anchor>` | `dimensify.send` |
| `spawn [world]` | `dimensify.spawn` |
| `setspawn` | `dimensify.setspawn` |
| `default [world]` | `dimensify.default` |
| `pair <overworld> [nether end]` | `dimensify.dimension.link` |
| `link <world> <nether\|end\|overworld> <destination\|none>` | `dimensify.dimension.link` |
| `inventory status` | `dimensify.inventory` |
| `inventory group <world> <group>` | `dimensify.inventory` |
| `anchor set <name>` | `dimensify.anchor` |
| `anchor delete <name>` | `dimensify.anchor` |
| `anchor list` | `dimensify.anchor` |
| `portal create <name>` | `dimensify.command.portal` and `dimensify.portal.create` |
| `portal delete <name>` | `dimensify.command.portal` and `dimensify.portal.delete` |
| `portal link <name> <world\|@anchor>` | `dimensify.command.portal` and `dimensify.portal.link` |
| `portal list` | `dimensify.command.portal` and `dimensify.list.portals` |
| `reload` | `dimensify.reload` |
| `cache [purge]` | `dimensify.cache` |

`go`, `spawn`, `setspawn`, `anchor set` and `portal create` require an in-game player. Other commands can be used from the server console or RCON. `send` requires an online target.

Tab completion filters commands by permission. Help shows command usage; it is not a list of permissions granted to the sender. Confirmation is tied to the sender who requested the operation and expires after 60 seconds.

See [[World Management|World-Management]], [[Travel and Respawning|Travel-and-Respawning]] and [[Portals and Dimension Links|Portals-and-Dimension-Links]] for examples.

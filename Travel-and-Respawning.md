# Travel and respawning

| Command | Purpose |
| --- | --- |
| `/dimensify go <world\|@anchor>` | Travel to a world or anchor |
| `/dimensify send <player> <world\|@anchor>` | Send an online player |
| `/dimensify spawn [world]` | Travel to a world's spawn; defaults to your current world |
| `/dimensify setspawn` | Save your position and facing as the current world's spawn |
| `/dimensify anchor set <name>` | Save a named destination |
| `/dimensify anchor delete <name>` | Remove a named destination |
| `/dimensify anchor list` | List anchors |
| `/dimensify default [world]` | Show or set the default login world |

See [[Command Permissions|Command-Permissions]] for access. `go`, `spawn`, `setspawn` and `anchor set` are player-only commands; run them in game. `send` can be used from the console or RCON.

## Spawns and anchors

Stand at the destination and run:

```text
/dimensify setspawn
/dimensify anchor set market
```

Then travel with:

```text
/dimensify spawn survival
/dimensify go @market
/dimensify send Innectic @market
```

Anchor names contain 1-50 letters, numbers, underscores or hyphens. `anchor set` replaces an existing anchor of the same name. Use the `@` prefix when travelling to an anchor; omit it when setting or deleting one.

Spawns and anchors use a nearby safe landing search inside the world border. Standing positions with dangerous blocks, liquids, insufficient headroom or no solid floor are not accepted. Travel fails if no safe destination is found.

Travelling to a registered unloaded world loads it. [[World access rules|World-Access]] and player limits apply to the travelling player, including when an administrator uses `send`.

## Login destination

```text
/dimensify default lobby
```

In `config.yml`:

```yaml
send_players_to_default_world_on_login: true
```

Reload the configuration or restart. This sends joining players to the selected default world's spawn. When disabled, normal saved login locations are retained, subject to world access checks.

The selected default world is protected from unloading, unregistering, deletion and regeneration. The main server world is always protected separately.

## Death respawns

```text
/dimensify modify survival respawn-world lobby
/dimensify modify survival bed-respawn true
/dimensify modify survival anchor-respawn true
```

These are properties of the world where the player dies. A valid bed or respawn anchor takes priority when its corresponding property is true. Disable that property to use the configured respawn-world instead.

Without a respawn-world, Dimensify uses the source world's spawn when no allowed bed or anchor takes priority. An unavailable or denied destination falls back to the main world when entry is permitted. A player is disconnected if respawn data cannot be prepared safely.

Cross-group respawns use the destination's [[inventory group|Inventory-Groups]]. Death inventory retention still follows Minecraft and other plugins' death-event rules; inventory groups do not automatically enable `keep_inventory`.

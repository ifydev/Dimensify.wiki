# World management

Commands start with `/dimensify`; `/dim` is an alias. Players need `dimensify.command.base` and the [[specific command permission|Command-Permissions]], or `dimensify.admin`.

| Command | Purpose |
| --- | --- |
| `create <type> <world> [options...]` | Create and register a world |
| `import <world> <environment> [generator]` | Register an existing world folder |
| `load <world>` | Load a registered world |
| `unload <world> [save=true\|false]` | Unload an empty world; saving defaults to true |
| `remove <world>` | Unload and unregister, keeping files |
| `delete <world>` | Request deletion of the active world |
| `clone <world> <new-world>` | Copy an empty world |
| `regen <world> [seed=...]` | Request regeneration |
| `confirm` | Confirm a pending delete or regeneration |
| `list` | Show registered worlds and load status |
| `info <world>` | Show saved settings and loaded player/chunk counts |
| `default [world]` | Show or change the default login world |

World names contain 1-50 letters, numbers, underscores or hyphens. Operating-system reserved names are rejected. Folders must be directly inside the server's world container.

## Create and import

```text
/dimensify create default survival structures seed=42
/dimensify import adventure normal
/dimensify import custom normal Terrain:mountains
```

For import, put the existing folder in the world container first. It must contain `level.dat`. Environments are `normal`, `nether` and `the_end`. Supply the custom generator when the imported world needs one.

Use `create` for a new folder and `import` for an existing one. See [[World Generation|World-Generation]] for types and options.

## Loading

```text
/dimensify unload survival
/dimensify load survival
/dimensify modify survival autoload true
```

Travel to a registered unloaded world loads it using its saved generation options and properties. A missing folder is reported rather than silently regenerated.

`autoload` controls startup loading. Existing worlds already loaded by the server are registered on startup. See [[Configuration]] for migration of the older preload list.

## Cloning

```text
/dimensify clone survival survival_copy
```

Move players out of the source first. The source unloads while its files are copied on a worker thread; both worlds load after copying finishes. The destination must not already exist. The main and default worlds cannot be cloned because they cannot be unloaded.

Clones retain generation and gameplay settings but get their own identity and inventory group. Aliases, dimension links and respawn-world links are cleared. Player data, statistics, advancements and session locks are excluded. A failed copy retains the partial destination folder for inspection.

## Removing and resetting

```text
/dimensify remove adventure
/dimensify delete survival_copy
/dimensify confirm
/dimensify regen resource seed=84
/dimensify confirm
```

`remove` keeps the world folder. `delete` removes the active world and archives its folder. `regen` creates fresh world data using its saved generation options and optional new seed.

Delete and regeneration require confirmation from the same command sender within 60 seconds. A new request replaces that sender's pending operation. Command access is checked again when confirming.

The main server world and selected default world cannot be unloaded, removed, deleted or regenerated. Empty worlds are required for unloading, removing and cloning. Delete and regeneration first move players to the main world and abort if evacuation or unloading fails.

Removing a world also removes its named portals and related links and anchors. See [[Backups and Recovery|Backups-and-Recovery]] for restoring archived data.

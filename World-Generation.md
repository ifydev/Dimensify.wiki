# World generation

```text
/dimensify create <type> <world> [options...]
```

Requires `dimensify.command.base` and `dimensify.dimension.create`, or `dimensify.admin`.

Types are `default` (also `normal`), `flat`, `amplified` and `large_biomes`. Environments are `normal`, `nether` and `the_end`.

| Option | Meaning |
| --- | --- |
| `seed=<value>` | Numeric seed or text seed |
| `env=<environment>` | Environment; defaults to `normal` |
| `structures=true\|false` | Structure generation; defaults to true |
| `structures` or `structure` | Enable structures |
| `generator=<plugin[:id]>` | Enabled plugin's custom generator |
| `biome=<namespaced-key>` | Single-biome provider |
| `generator-settings=<json>` | Generator settings, including flat-world layers |

Options use `key=value`; unknown or empty options are rejected. Text seeds use their Java string hash. Generation options are saved in `worlds.yml` for subsequent loads and regeneration.

## Examples

```text
/dimensify create default survival seed=42 structures
/dimensify create amplified mountains seed=mountains
/dimensify create large_biomes wide_world structures=false
/dimensify create default survival_nether env=nether seed=42
/dimensify create default survival_the_end env=the_end seed=42
/dimensify create default desert biome=minecraft:desert
```

## Custom generators

```text
/dimensify create default custom generator=Terrain:mountains
/dimensify import existing_custom normal Terrain:mountains
/dimensify generators
```

Replace `Terrain:mountains` with the plugin and optional generator ID documented by that generator's author. Install and enable that plugin first. Loading fails when the configured plugin is missing or does not provide a generator.

`generators` lists enabled plugins for reference; it does not guarantee that each plugin provides a world generator.

## Superflat layers

```text
/dimensify create flat building generator-settings={"biome":"minecraft:plains","layers":[{"block":"minecraft:bedrock","height":1},{"block":"minecraft:dirt","height":2},{"block":"minecraft:grass_block","height":1}]}
```

The settings must be a JSON object. Spigot's flat generator expects a valid biome and layers. Dimensify also accepts settings containing spaces, but a single-line command is easier to enter.

Use [[World Management|World-Management]] to regenerate a world with saved settings. Changing generation options does not rewrite existing chunks. Imported worlds retain their existing world data; Dimensify records the environment and optional generator supplied during import rather than discovering every custom preset from that data.

The older `customized` and `default_1_1` world types are no longer supported.

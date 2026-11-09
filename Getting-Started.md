# Getting started

1. Download `DimensifySpigot.jar` from [Releases](https://github.com/ifydev/Dimensify/releases), choosing v1.1.0 when available.
2. Use Spigot 26.3 and Java 25.
3. Put the JAR in your server's `plugins` folder. The API is bundled.
4. Start the server to generate `plugins/Dimensify/config.yml` and `worlds.yml`.
5. Stop the server before changing database connection settings, then restart.

SQLite is the default. Spigot downloads the configured JDBC libraries from Maven Central on first startup. See [[Configuration]] for MySQL and flat-file storage.

## First world

Run in the server console, without leading slashes:

```text
dimensify create default survival structures seed=42
dimensify pair survival
dimensify modify survival difficulty hard
dimensify modify survival_nether difficulty hard
dimensify modify survival_the_end difficulty hard
dimensify send Innectic survival
```

Replace the player name with an online player. `pair survival` creates missing `survival_nether` and `survival_the_end` worlds and links all three. Existing unregistered folders must be imported first.

Once in the world, run these as a player:

```text
/dimensify setspawn
/dimensify anchor set survival_spawn
```

Other players can use `/dimensify go survival` or `/dimensify go @survival_spawn` when permitted.

## Administration

Operators receive `dimensify.admin` by default. This grants access to all management commands. Other players need `dimensify.command.base` plus the relevant [[command permission|Command-Permissions]].

World entry has separate [[access rules|World-Access]]. An explicit world-deny permission still applies to an administrator.

Inventory separation is disabled by default. Configure [[Inventory Groups|Inventory-Groups]] before using separate creative and survival inventories.

## Building

Use `./gradlew clean build`, or `gradlew.bat clean build` on Windows, with the configured Java 25 toolchain.

Install `DimensifySpigot/build/libs/DimensifySpigot.jar`. The standalone API is `API/build/libs/DimensifyAPI.jar`. The Sponge JAR is a placeholder.

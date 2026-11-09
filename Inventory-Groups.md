# Inventory groups

Inventory separation is disabled by default. When enabled, each world starts in its own group unless assigned a shared one.

## Enable separation

With no players online, edit `plugins/Dimensify/config.yml`:

```yaml
inventories:
  enabled: true
  separate:
    - inventory
    - ender-chest
    - experience
    - health
    - hunger
    - potion-effects
```

Run `/dimensify reload` from the console, or restart the server. Changing enablement or the separated fields requires an empty server.

## Share a group

```text
/dimensify inventory group survival survival
/dimensify inventory group survival_nether survival
/dimensify inventory group survival_the_end survival
/dimensify inventory group creative creative
/dimensify inventory status
```

These commands require `dimensify.inventory` and the base permission, or admin access. `modify <world> inventory-group <group>` also works with the world-modify permission.

Move players out of a world before changing its group. Group names contain 1-50 letters, numbers, underscores or hyphens and are matched in lowercase.

Worlds assigned to `survival` share the selected state. Entering `creative` switches to a separate saved state. [[Pairing dimensions|Portals-and-Dimension-Links]] does not assign inventory groups automatically.

## What is separated

| Entry | State |
| --- | --- |
| `inventory` | Inventory, armor, offhand and selected hotbar slot |
| `ender-chest` | Ender Chest contents |
| `experience` | Level, level progress and total experience |
| `health` | Health, limited to the player's current maximum |
| `hunger` | Food level, saturation and exhaustion |
| `potion-effects` | Potion effects and fire duration |

Remove an entry from `separate` to carry that state across every group. These selections apply globally; worlds in a group share every selected field.

Set [[gamemode properties|World-Properties]] on both survival and creative worlds when those modes should be enforced. Gamemode is a world property rather than an inventory-group snapshot.

## Saving and switching

The first visit to a new group starts with empty inventories and default player stats. State is saved before cross-group travel, on quit, every minute, and on shutdown.

Cancelled teleports leave the destination state unapplied. Put away any item held on the inventory cursor before changing groups. Corrupt player data blocks loading rather than being overwritten with an empty inventory.

Snapshots are stored in `plugins/Dimensify/players/<uuid>.yml`. If a player logs back into the same active group, normal server-saved player data is retained; logging into another group restores that group's saved state.

Death follows the source world's normal inventory and XP retention rules. A respawn in another group loads the destination state while retaining the source group's appropriate post-death state.

Back up the player snapshots together with normal Minecraft player data and configuration. See [[Backups and Recovery|Backups-and-Recovery]].

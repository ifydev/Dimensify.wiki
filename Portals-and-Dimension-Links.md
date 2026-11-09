# Portals and dimension links

Dimension links route ordinary Nether and End portals between worlds. Named portals override those links for their registered portal area.

## Pair worlds

```text
/dimensify pair survival
```

This creates missing `survival_nether` and `survival_the_end` worlds using the Overworld's seed, then sets their return links to `survival`. Existing folders must be imported before pairing.

To use existing registered worlds:

```text
/dimensify pair survival underworld final_dimension
```

The three arguments must be a normal world, a Nether world and an End world, in that order. Pairing does not automatically merge inventories. See [[Inventory Groups|Inventory-Groups]] to share them.

## One-way links

```text
/dimensify link survival nether underworld
/dimensify link underworld overworld survival
/dimensify link survival end final_dimension
/dimensify link final_dimension overworld survival
/dimensify link survival nether none
```

`link` changes only the specified direction. `none` clears that explicit link; it does not disable Minecraft's ordinary portal behavior.

Both `pair` and `link` require `dimensify.dimension.link` plus the base command permission, or admin access.

## Scaling and controls

```text
/dimensify modify survival coordinate-scale 1
/dimensify modify underworld coordinate-scale 8
/dimensify modify lobby nether-portals false
/dimensify modify lobby end-portals false
```

Nether coordinates use source scale divided by destination scale. With the defaults above, Overworld `(800, -400)` maps to Nether `(100, -50)`. Default scale is `8` for Nether environments and `1` elsewhere.

Nether links use vanilla portal searching and creation. End links route to the paired dimension. Links also apply to non-player entities. Player entry remains subject to [[World Access|World-Access]].

`nether-portals` and `end-portals` default to true. Setting either false blocks that portal type in the source world, including named portals of that type.

## Named portals

Build and light a normal Nether portal. Face its front and look directly at a corner portal block, then run in game:

```text
/dimensify portal create market_gate
/dimensify portal link market_gate lobby
/dimensify portal link market_gate @market
/dimensify portal list
/dimensify portal delete market_gate
```

Portal names follow the same name rules as worlds. `create` is player-only because it uses the block you are looking at. `link` replaces the destination with either a registered world or an existing anchor.

A named portal sends players to the world's spawn or anchor using a safe landing search. It overrides the ordinary dimension link while it has a destination. Inventory changes follow the destination world's group.

Deleting the registration leaves the physical frame and portal blocks in place. Removing a world cleans up its related portal registrations, dimension links and anchors.

Players need `dimensify.command.portal` and the specific portal permission, in addition to `dimensify.command.base`. See [[Command Permissions|Command-Permissions]].

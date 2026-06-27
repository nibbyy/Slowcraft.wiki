# Changelog

This page covers Slowcraft’s major changes across each public release. Releases are listed newest first.

---

## 0.6 — Compatibility and polish

**Minecraft 26.1.2 / 26.2 · Fabric**

Version 0.6 is mostly a cleanup and compatibility update, also bridging the versions between 26.1.2 and 26.2 to use a single jar

### Minecraft 26.2 support

Slowcraft should now work on both Minecraft 26.1.2 and 26.2 with one mod jar.

### Data-driven SlowTools

The `display` field is now optional.

If you leave it out, you can give your SlowTool its own item model and texture through resource files, like a normal datapack/resource pack item.

The overlay can still be turned on or off with `show_overlay`.

### Java API

Added a public `SlowItems.registerSlowTool(...)` helper for mods that want to register Java-driven SlowTools a little more directly.

### Safer internals

Added more validation around SlowTool definitions, Java configs, sounds, timing, and `damage_tool_shapeless` recipes.

JEI integration also handles reloads more gracefully now.

---

## [0.5](https://modrinth.com/mod/slowcraft/version/0.5) — Data-Driven SlowTools

**Minecraft 26.1.2 · Fabric**

Version 0.5 introduces data-driven SlowTools for modpack/datapack authors!

This is Slowcraft’s largest update so far.

### Data-driven SlowTools

SlowTools can now be created with datapacks!

### Creative Mode tab

Slowcraft now provides its own Creative Mode tab.

Data-driven SlowTools are added automatically.

Java-created SlowTools are not added automatically, but can be opted into it.

### Commands

- Added `/slowcraft list` for listing all registered SlowTools
- Added `/slowcraft give` for easily giving Data-driven SlowTools

---

## [0.4.5](https://modrinth.com/mod/slowcraft/version/XBmlWTlX) — JEI crafting recipe support

**Minecraft 26.1.2**

Added a JEI crafting extension for `slowcraft:damage_tool_shapeless`.

These recipes now appear in JEI’s normal Crafting category, showing both the input ingredient and the tool used by the recipe.

---

## [0.4.4](https://modrinth.com/mod/slowcraft/version/ekwX9Ycf) — Damage Tool Shapeless recipes

**Minecraft 26.1.2**

Added the `slowcraft:damage_tool_shapeless` recipe serializer.

This serializer is useful for recipes involving tools that should lose durability without being consumed entirely.

---

## [0.4.3](https://modrinth.com/mod/slowcraft/version/2hbS172e)

**Minecraft 26.1.2**

SlowTools now define their initial damage as part of the item itself instead of relying on every recipe to set it.

This also removes the need for recipe authors to manually initialize the durability bar.

---

## [0.4.2](https://modrinth.com/mod/slowcraft/version/zRtpe86w)

**Minecraft 26.1.2**

Corrected the Progressive Crafting recipe category in JEI.

SlowTools are also blocked from grindstone processing. Because Slowcraft uses durability to store crafting progress, repairing a SlowTool in a grindstone could otherwise reset or alter that progress.

---

## [0.4](https://modrinth.com/mod/slowcraft/version/ywZHalsL)

**Minecraft 26.1.2**

Added Slowcraft JEI integration.

The number of outputs supported by a SlowTool is capped at four, keeping the recipe display readable and giving integrations a predictable layout.

---

## [0.3](https://modrinth.com/mod/slowcraft/version/mfJTZ8XG)

**Minecraft 26.1.2**

Expanded SlowTools from a single primary output and return item into a general list of item outputs.

Each output can specify its own stack count, allowing one SlowTool to produce several different items when completed.

This release allows an arbitrary number of outputs. This is later capped at four in version 0.4 to provide a consistent interface for JEI and other integrations.

---

## [0.2](https://modrinth.com/mod/slowcraft/version/H3kdvOi8)

**Minecraft 26.1.2**

Slowcraft has been rewritten for Minecraft 26.1.2.

SlowTools are now easier to register and configure like ordinary Minecraft items while retaining their progressive-crafting behavior.

---

## [0.1](https://modrinth.com/mod/slowcraft/version/5v0HokDl)

**Minecraft 1.21.1**

The first public Slowcraft release.

This release establishes the core SlowTool logic: hold right-click, watch the durability bar fill, and receive the configured result when the process finishes.

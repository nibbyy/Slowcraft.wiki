# Commands and Integrations

Slowcraft includes a few commands which you may find useful.

### `/slowcraft list`

This command prints two lists, one lists all data-driven SlowTools and lists all java-driven ones.

**Note:** May be useful for data/modpack authors to find their data-driven SlowTool definition ID's.

The command only displays information and doesn't require operator permissions.

### `/slowcraft give` - for Data-driven SlowTools

```text
/slowcraft give examplemod:string_weaving
```

To give it to someone else:

```text
/slowcraft give examplemod:string_weaving PlayerName
```

The command suggests loaded definition IDs as you type and checks that the chosen definition exists.

If you run the command from the server console, you'll need to specify a player.

### Using Vanilla `/give`

You can also create a data-driven SlowTool with Minecraft's regular `/give` command:

```text
/give @s slowcraft:slowtool[slowcraft:slow_tool='examplemod:string_weaving']
```

## Giving Java-driven SlowTools

Java-driven SlowTools use their normal registered item IDs:

```text
/give @s examplemod:string_weaving
```

## Creative tab

Data-driven SlowTools are added to Slowcraft's creative tab unless their definition contains:

```json
{
  "exclude_from_creative": true
}
```

Java-driven SlowTools are only added when their configuration includes:

```java
.addToCreative()
```

## IDE Integration

Slowcraft includes a JSON schema for auto-completion of SlowTool definition .json's (datapack/modpack authors).

Information on it, and installation instructions, can be found [here](https://github.com/nibbyy/Slowcraft/releases/tag/JSON-Schema).

## JEI integration

When JEI is installed, Slowcraft:

- Adds a Progressive Crafting recipe category
- Shows each SlowTool's outputs and crafting time
- Adds loaded data-driven SlowTools automatically
- Adds Java-driven SlowTools unless they use `.excludeFromJEI()`
- Gives each visible SlowTool an Information page
- Shows `damage_tool_shapeless` recipes in the crafting category

## Grindstone protection

SlowTools use their durability bars to store crafting progress, so letting a grindstone repair them would cause problems.

Slowcraft prevents both data-driven and Java-driven SlowTools from being placed in a grindstone.
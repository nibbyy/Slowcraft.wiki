# Commands and Integrations

Slowcraft provides commands for inspecting and giving data-driven SlowTools.

## Listing SlowTools

```text
/slowcraft list
```

This displays:

1. Loaded data-driven definition IDs
2. Registered Java-driven SlowTool item IDs

The command is read-only.

## Giving data-driven SlowTools

Give a definition to yourself:

```text
/slowcraft give examplemod:string_weaving
```

Give one to another player:

```text
/slowcraft give examplemod:string_weaving PlayerName
```

The command provides suggestions and validation.

## Using vanilla `/give`

Data-driven SlowTools can also be created with Minecraft's ordinary `/give` command:

```text
/give @s slowcraft:slowtool[slowcraft:slow_tool='examplemod:string_weaving']
```

Java-driven SlowTools use their registered item IDs:

```text
/give @s examplemod:string_weaving
```

## Creative tab behavior

Data-driven definitions appear automatically unless they contain:

```json
{
  "exclude_from_creative": true
}
```

Java-driven SlowTools appear only when their configuration contains:

```java
.addToCreative()
```

## JEI integration

When JEI is installed:

- Adds a Progressive Crafting category which displays the SlowTool, outputs, and time it takes
- Data-driven SlowTools are automatically registered (as distinct ingredient subtypes of slowtool)
- Java-driven SlowTools appear unless configured with `.excludeFromJEI()`
- SlowTools have an Information page
- `damage_tool_shapeless` recipes appear in the crafting category

## Grindstone protection

Slowcraft prevents Java-driven and data-driven SlowTools from being processed in a grindstone.

This prevents the grindstone from repairing their progress bars or clearing components used to store SlowTool state.
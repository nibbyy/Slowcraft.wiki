# Data-Driven SlowTools

Data-driven SlowTools allow modpack and datapack authors to easily create progressive-crafting SlowTools without writing Java or registering new Minecraft items.

In order to create a new Data-Driven SlowTool, you must create a definition and a recipe for it, as explained below.

Every definition uses Slowcraft's shared template item:

```text
slowcraft:slowtool
```

A component on that item identifies which data-driven definition it uses.

## Definition Location

Place definitions at:

```text
data/<namespace>/slowcraft/slow_tool/<path>.json
```

The namespace and path become the definition/item's ID.

For example:

```text
data/examplemod/slowcraft/slow_tool/string_weaving.json
```

would create the item definition/ID:

```text
examplemod:string_weaving
```

## Example Definition

The fields in this example are explained further below.

```json
{
  "display": "minecraft:string",
  "outputs": [
    "minecraft:white_wool",
    {
      "id": "minecraft:stick",
      "count": 2
    }
  ],
  "use_time": 30,
  "name": {
    "text": "String Weaving",
    "italic": false
  },
  "exclude_from_creative": false,
  "show_overlay": true
}
```

## Definition Fields

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `display` | Yes | — | Item texture rendered as the SlowTool's base texture |
| `outputs` | Yes | — | Between one and four output stacks |
| `use_time` | Yes | — | Required use time in seconds; must be at least `1` |
| `name` | No | `slowtool` | Item name from Minecraft text component (can be translatable) |
| `exclude_from_creative` | No | `false` | Excludes the item from Slowcraft's creative tab |
| `show_overlay` | No | `true` | Renders the progressive-crafting texture above the display item texture |

## Item Stack Values

`display` and each entry in `outputs` accept an item ID:

```json
"minecraft:string"
```

For `display`, this means the SlowTool will use `minecraft:string`'s item texture, overlaid with Slowcraft's progressive-crafting icon.
Set `"show_overlay": false` to display only the item texture supplied by `display`, and exclude the progressive-crafting overlay.

For the `outputs`, you can use the object form to specify a count:

```json
{
  "id": "minecraft:stick",
  "count": 2
}
```

or further item components:

```json
{
  "id": "minecraft:stick",
  "components": {
    "minecraft:enchantable": {
      "value": 10
    }
  }
}
```

## Creating the item recipe

The definition describes the SlowTool's behavior. A separate recipe creates the actual item.

The recipe result must use `slowcraft:slowtool` and attach the definition through the `slowcraft:slow_tool` component.

For example:

```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "SS",
    "SS"
  ],
  "key": {
    "S": "minecraft:string"
  },
  "result": {
    "id": "slowcraft:slowtool",
    "components": {
      "slowcraft:slow_tool": "examplemod:string_weaving"
    }
  }
}
```

This separation allows shaped, shapeless, and other component-capable recipe serializers to create the same SlowTool.

## Creative Tab Behavior

Data-driven definitions appear in Slowcraft's creative tab automatically.

To hide one, add:

```json
{
  "exclude_from_creative": true
}
```

This only affects the creative tab, in case you're using your own. Recipes and commands can still create the item.

## Reloading Definitions

SlowTool definitions are dynamic-registry entries.

Restart the world or server after adding, removing, or modifying definitions. A normal `/reload` should not be expected to load new items.

## Other Pages

- [Commands and Integrations](https://github.com/nibbyy/Slowcraft/wiki/Commands%E2%80%90and%E2%80%90Integrations)
- [Damage Tool Shapeless Recipes](https://github.com/nibbyy/Slowcraft/wiki/Damage%E2%80%90Tool%E2%80%90Shapeless%E2%80%90Recipes)
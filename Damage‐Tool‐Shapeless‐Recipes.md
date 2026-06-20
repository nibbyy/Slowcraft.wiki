# Damage Tool Shapeless Recipes

Slowcraft also provides a simple custom recipe serializer, `slowcraft:damage_tool_shapeless`, which can allow for the creation of recipes which require a tool and an input item. The input item is consumed, and the tool is damaged by an amount (default 1).

Use `slowcraft:damage_tool_shapeless` when a recipe should use a tool without consuming it outright.

Instead, the tool is returned with some extra damage:

```text
slowcraft:damage_tool_shapeless
```

The crafting grid should contain exactly two non-empty stacks:

1. The ingredient being consumed
2. The tool being used

Because the recipe is shapeless, their positions don't matter.

## Example

This recipe cuts white wool into two pieces of string and damages the shears by one point:

```json
{
  "type": "slowcraft:damage_tool_shapeless",
  "input": "minecraft:white_wool",
  "tool": "minecraft:shears",
  "result": {
    "id": "minecraft:string",
    "count": 2
  },
  "tool_damage": 1
}
```

## Fields

| Field | Required | Default | What it does |
| --- | --- | --- | --- |
| `type` | Yes | — | Must be `slowcraft:damage_tool_shapeless` |
| `input` | Yes | — | Chooses the ingredient that gets consumed |
| `tool` | Yes | — | Chooses the tool that gets returned |
| `result` | Yes | — | Sets the recipe output |
| `tool_damage` | No | `1` | Sets how much damage is added to the tool |

## What happens to the tool?

- One copy of the tool is returned.
- A positive `tool_damage` value adds that much damage.
- If the added damage would break the tool, it isn't returned.
- A value of zero or less returns the tool unchanged.
- Items that can't take damage are also returned unchanged.

When JEI is installed, these recipes appear in its normal crafting category.
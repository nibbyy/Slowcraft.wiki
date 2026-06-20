# Damage Tool Shapeless Recipes

Slowcraft provides a shapeless recipe serializer that consumes an input while returning a damaged tool.

```text
slowcraft:damage_tool_shapeless
```

The crafting grid must contain exactly two non-empty stacks:

1. One matching `input`
2. One matching `tool`

Their positions do not matter.

## Example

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

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `type` | Yes | — | Must be `slowcraft:damage_tool_shapeless` |
| `input` | Yes | — | Ingredient consumed by the recipe |
| `tool` | Yes | — | Ingredient returned after crafting |
| `result` | Yes | — | Item stack produced by the recipe |
| `tool_damage` | No | `1` | Damage added to the returned tool |

## Returned-tool behavior

- The tool is copied with a count of one.
- Positive `tool_damage` values add damage to damageable tools.
- If the resulting damage reaches the tool's maximum damage, the tool breaks and is not returned.
- Zero or negative damage returns the tool unchanged.
- Non-damageable items are returned unchanged.

When JEI is installed, these recipes appear in JEI's normal crafting category.
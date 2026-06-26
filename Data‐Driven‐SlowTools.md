# Creating Data-Driven SlowTools

**Note:** The 'display' field is being reworked to be optional, so data-driven SlowTools can have a custom item texture like other datapack-registered items.

Make sure your project has [Slowcraft](https://modrinth.com/mod/slowcraft) installed!

This page will walk modpack and datapack authors through adding progressive crafting SlowTools to their datapack.

## Defining a SlowTool

To add SlowTools to your datapack, place a .json at the following location:

```text
data/<namespace>/slowcraft/slow_tool/<path>.json
```

`<namespace>` and `<path>` are the item's definition ID.

For example:

```text
data/examplemod/slowcraft/slow_tool/string_weaving.json
```

Would create a SlowTool item with the definition ID:

```text
examplemod:string_weaving
```

You'll use this definition ID later when creating a recipe for your SlowTool.

**Note:** You can also view all of your registered SlowTool definition ID's with `/slowcraft list`

## Example Definition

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
| `display` | Yes | — | An item to use as the texture for the SlowTool. An overlay is placed on top of the texture |
| `outputs` | Yes | — | The item(s) to give to the player when the craft finishes; 1-4 `outputs` are allowed |
| `use_time` | Yes | — | Sets the amount of time the SlowTool takes to craft in seconds; must be at least `1` |
| `name` | No | `slowtool` | Sets the item's name. Can be translatable |
| `exclude_from_creative` | No | `false` | Removes the SlowTool from Slowcraft's creative tab |
| `show_overlay` | No | `true` | When false, the overlay is not placed over top of the item's texture |

### `display`

For the `display` field, use an item ID:

```json
"minecraft:string"
```

Your SlowTool will now look like `minecraft:string`, with Slowcraft's progressive-crafting overlay drawn on top of it. You can define items from installed mods as well.

If you don't want the overlay, you can disable it:

```json
{
  "display": "minecraft:string",
  "show_overlay": false
}
```

### `outputs`

`outputs` is an array `[]`, and are defined as item IDs:

```json
{
  "outputs": [
    "minecraft:white_wool"
  ],
}
```

Outputs can also specify an amount, up to 99:

```json
{
  "outputs": [
    {
      "id": "minecraft:stick",
      "count": 2
    }
  ],
}
```

You may have up to four `outputs`:

```json
{
  "outputs": [
    {
      "id": "minecraft:stick",
      "count": 2
    },
    "minecraft:white_wool",
    {
      "id": "minecraft:dirt",
      "count": 99
    },
    "minecraft:diamond"
  ],
}
```

They may also include components:

```json
{
  "outputs": [
    {
      "id": "minecraft:stick",
      "components": {
        "minecraft:enchantable": {
          "value": 10
        }
      }
    }
  ],
}
```

## Creating a SlowTool Recipe

Behind the scenes, data-driven SlowTools are built using data components on a template item.

This means for your SlowTool's recipe, the result should be item ID `slowcraft:slowtool`, with your SlowTool definition ID placed in the `slowcraft:slow_tool` components field.

Using a shaped recipe as an example:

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

The important bit is the last part. The `result` of the recipe is `slowcraft:slowtool`, and under `components` we add `slowcraft:slow_tool` pointing to your SlowTool's definition ID as `<namespace>:<path>`. In the example we've been using, that would be `examplemod:string_weaving`.

**Note:** If you're unsure what your SlowTool's definition ID is, use `/slowcraft list`. This should list any registered SlowTool definition .json's in `data/<namespace>/slowcraft/slow_tool/`

## Creative Tab

Data-driven SlowTools are added to Slowcraft's creative tab automatically.

If you're adding the item to your own tab, or don't want it visible in Creative, add:

```json
  {
    "exclude_from_creative": true
  }
```

This only hides it from Slowcraft's tab. Recipes and commands will still work.

## Reloading

A normal `/reload` will not load a new definition. You'll need to restart the world/server for any changes made to them.

## Example Datapack

An example Datapack, along with information for it, can be found [here](https://github.com/nibbyy/Slowcraft/releases/tag/Datapack).

## IDE Integration

Slowcraft includes a JSON schema for auto-completion of SlowTool definition .json's

Information on it, and installation instructions, can be found [here](https://github.com/nibbyy/Slowcraft/releases/tag/JSON-Schema).

## Next Step

You're done! But Slowcraft includes a few commands which you may find useful:

- [Commands and Integrations](https://github.com/nibbyy/Slowcraft/wiki/Commands%E2%80%90and%E2%80%90Integrations)
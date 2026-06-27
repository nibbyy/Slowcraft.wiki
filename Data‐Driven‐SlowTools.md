# Creating Data-Driven SlowTools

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
| `outputs` | Yes | — | The item(s) to give to the player when the craft finishes; 1-4 `outputs` are allowed |
| `use_time` | Yes | — | Sets the amount of time the SlowTool takes to craft in seconds; must be at least `1` |
| `display` | No | — | An item to use as the texture for the SlowTool. An overlay is placed on top of the texture |
| `name` | No | `slowtool` | Sets the item's name. Can be translatable |
| `exclude_from_creative` | No | `false` | Removes the SlowTool from Slowcraft's creative tab |
| `show_overlay` | No | `true` | When false, the overlay is not placed over top of the item's texture |

### `outputs`

`outputs` is an array `[]`

They can be as simple as an item ID:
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

**Note:** `outputs` cannot be air

### `use_time`

`use_time` is how long the SlowTool takes to finish, in seconds.

```json
{
  "use_time": 30
}
```

This means the SlowTool would take 30 seconds to complete.

`use_time` must be at least `1`.

### `name`

Optional, but highly recommended. If you leave it out, the item will have the default name `SlowTool`.

You can give it a custom name by adding the `name` field:
```json
{
  "name": {
    "text": "String Weaving",
    "italic": false
  }
}
```

You can also use translated text components, for language files.

### `display`

An optional field which assigns our SlowTool's texture as an existing item's texture underneath the progressive-crafting overlay.

This is defined as an item ID, such as:
```json
"minecraft:string"
```

Your SlowTool will now look like `minecraft:string`, with Slowcraft's progressive-crafting overlay drawn on top of it. You can define items from installed mods as well.

This is mostly a convenience field for when you just want to borrow the look of an existing item for a SlowTool.

### `show_overlay`

`show_overlay` controls whether Slowcraft draws its progressive-crafting overlay on top of the SlowTool's item texture.

By default, this is `true`.

If you want the SlowTool to only use its own item texture, set it to false:
```json
{
  "show_overlay": false
}
```

This works whether you're using `display`, or your own item model/resource files.

### `exclude_from_creative`

Data-driven SlowTools are added to Slowcraft's creative tab automatically.

If you're adding the item to your own tab, or don't want it visible in Creative, add:

```json
{
  "exclude_from_creative": true
}
```

This only hides it from Slowcraft's tab. Recipes and commands will still work.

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

In the example we've been using, that would be:
```text
examplemod:string_weaving
```

**Note:** If you're unsure what your SlowTool's definition ID is, use `/slowcraft list`. This should list any registered SlowTool definition .json's in `data/<namespace>/slowcraft/slow_tool/`

## SlowTool Item Texture

If you leave the `display` field out, Slowcraft will instead look for an item model using your SlowTool's definition ID, just like a normal datapack item.

So our example definition definition:
```text
data/examplemod/slowcraft/slow_tool/string_weaving.json
```

Has the definition ID:
```text
examplemod:string_weaving
```

And can use item model/resource files for:
```text
examplemod:string_weaving
```

This lets you give a data-driven SlowTool its own texture, like a normal item, instead of borrowing one from an existing item.

If you need more information, check the [Minecraft Wiki's datapack page](https://minecraft.wiki/w/Data_pack) page.

## Reloading

SlowTool definitions are datapack data, so you can use `/reload` after changing them.

If a definition's `use_time` changes, existing SlowTool stacks will try to adjust their saved progress safely.

## Example Datapack

An example Datapack, along with information for it, can be found [here](https://github.com/nibbyy/Slowcraft/releases/tag/Datapack).

## IDE Integration

Slowcraft includes a JSON schema for auto-completion of SlowTool definition .json's

Information on it, and installation instructions, can be found [here](https://github.com/nibbyy/Slowcraft/releases/tag/JSON-Schema).

## Next Step

You're done! But Slowcraft includes a few commands which you may find useful:

- [Commands and Integrations](https://github.com/nibbyy/Slowcraft/wiki/Commands%E2%80%90and%E2%80%90Integrations)
# Creating Data-Driven SlowTools

Make sure your project has [Slowcraft](https://modrinth.com/mod/slowcraft) installed!

This page will walk modpack and datapack authors through adding progressive crafting SlowTools to their datapack.

We'll use Slowcraft's example datapack as the running example here. Its namespace is:
```text
slowcraft_examples
```

So the example SlowTool we'll make is:
```text
slowcraft_examples:string_weaving
```

## Defining a SlowTool

To add SlowTools to your datapack, place a .json at the following location:
```text
data/<namespace>/slowcraft/slow_tool/<path>.json
```

`<namespace>` and `<path>` are the item's definition ID.

For example:
```text
data/slowcraft_examples/slowcraft/slow_tool/string_weaving.json
```

Would create a SlowTool item with the definition ID:
```text
slowcraft_examples:string_weaving
```

You'll use this definition ID later when creating a recipe for your SlowTool.

**Note:** You can also view all of your registered SlowTool definition ID's with `/slowcraft list`

## Example Definition

Here is the String Weaving definition from the example datapack, plus some extra fields:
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

This creates a SlowTool that looks like string, takes 30 seconds to finish, and gives the player White Wool and 2 Sticks.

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

<details>
  <summary>Outputs can also specify an amount, up to 99:</summary>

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

The String Weaving example uses both forms:

```json
{
  "outputs": [
    "minecraft:white_wool",
    {
      "id": "minecraft:stick",
      "count": 2
    }
  ]
}
```
</details>

<details>
  <summary>You may have up to four `outputs`:</summary>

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
</details>

<details>
  <summary>They may also include components:</summary>

```json
{
  "outputs": [
    {
      "id": "minecraft:stick",
      "components": {
        "minecraft:custom_name": {
          "text": "A Very Important Stick"
        }
      }
    }
  ]
}
```
</details>

**Note:** `outputs` cannot be air, and you need at least one output.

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

`display` is optional, and lets your SlowTool borrow the look of an existing item.

This is defined as an item ID, such as in our String Weaving example:
```json
"minecraft:string"
```

Your SlowTool will now look like `minecraft:string`, with Slowcraft's progressive-crafting overlay drawn on top of it. You can define items from installed mods as well.

This is mostly a convenience field for when you just want to borrow the look of an existing item for a SlowTool.

For information on adding your own item textures, check the [SlowTool Item Texture](https://github.com/nibbyy/Slowcraft/wiki/Data%E2%80%90Driven%E2%80%90SlowTools#slowtool-item-texture) section, under "Using your own item model and texture"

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

Here is the String Weaving recipe from the example datapack:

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
      "slowcraft:slow_tool": "slowcraft_examples:string_weaving"
    }
  }
}
```

The important bit is the last part. The `result` of the recipe is `slowcraft:slowtool`, and under `components` we add `slowcraft:slow_tool` pointing to your SlowTool's definition ID as `<namespace>:<path>`.

In the example we've been using, that would be:
```text
slowcraft_examples:string_weaving
```

**Note:** If you're unsure what your SlowTool's definition ID is, use `/slowcraft list`

## SlowTool Item Texture

There are two ways to decide what a data-driven SlowTool looks like.

The simplest way is to use the `display` field:
```json
{
  "display": "minecraft:string"
}
```
This example makes the SlowTool render like `minecraft:string`, with Slowcraft's overlay drawn on top by default.

This is nice when you just want to borrow the look of an existing item. If you want the SlowTool to have its own texture, you can leave `display` out instead, as explained in the spoiler below.

<details>
  <summary>Using your own item model and texture</summary>

If you want the SlowTool to have its own texture, leave `display` out.

When `display` is omitted, Slowcraft looks for an item model using the SlowTool's definition ID.

For String Weaving, the definition file is:
```text
data/slowcraft_examples/slowcraft/slow_tool/string_weaving.json
```

So the definition ID is:
```text
slowcraft_examples:string_weaving
```

So the matching item/model/texture files would be something like:
```text
assets/slowcraft_examples/items/string_weaving.json
assets/slowcraft_examples/models/item/string_weaving.json
assets/slowcraft_examples/textures/item/string_weaving.png
```

The item file might look like this:
```json
{
  "model": {
    "type": "minecraft:model",
    "model": "slowcraft_examples:item/string_weaving"
  }
}
```

And the model file might look like this:
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "slowcraft_examples:item/string_weaving"
  }
}
```

The names are just examples, but the idea is:
- the SlowTool definition is in `data/...`
- the item/model/texture files is in `assets/...`
- the definition ID is what connects them together

So this is more like making item textures through a resource pack, not through a datapack alone.

If you're new to pack file layouts, the Minecraft Wiki pages for [datapacks](https://minecraft.wiki/w/Data_pack) and [resource packs](https://minecraft.wiki/w/Resource_pack) are good references.
</details>

### Hiding the overlay

By default, Slowcraft draws its progressive-crafting overlay on top of the item.

If your custom texture already looks how you want, you can turn the overlay off:
```json
{
  "show_overlay": false
}
```

This works whether you're using `display`, or your own item model and texture files.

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
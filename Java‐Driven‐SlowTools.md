# Java-Driven SlowTools

Java-driven SlowTools are normal registered items that extend Slowcraft's `SlowTool` class. They're created and registered in a similar manner to Items in Fabric.

## Installing Slowcraft

There isn't a dedicated maven for this project; you'll first have to [add Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to your project.

Then, add Slowcraft to your `dependencies` field:
```json
dependencies {
	implementation "maven.modrinth:slowcraft:<Version ID>"
}
```
`<Version ID>` can be found on the [versions](https://modrinth.com/mod/slowcraft/versions) download page. Click on the version you're using and check its `metadata` to find it.

## Registering a SlowTool

Registering a SlowTool should feel fairly similar to [registering an Item in Fabric](https://docs.fabricmc.net/develop/items/first-item)

Slowcraft includes a helper method for registering Java-driven SlowTools:
```java
SlowItems.registerSlowTool(identifier, config)
```

Unlike older versions (under 0.6), you no longer **need** to write your own registration helper. You may still do so, as explained below.

Here's a basic example of registering a new SlowTool:
```java
public static final SlowTool STRING_WEAVING = SlowItems.registerSlowTool(
    Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "string_weaving"),
    SlowTool.config()
        .itemOutput(Items.WHITE_WOOL)
        .itemOutput(Items.STICK, 2)
        .useTime(30)
        .addToCreative()
);
```
Just like with any other registered item, replace `ExampleMod.MOD_ID` with your own mod's namespace.

<details>
  <summary>Optional: Custom Item Properties</summary>

If you need to pass your own `Item.Properties` to your SlowTool, use the longer overload:

```java
public static final SlowTool STRING_WEAVING = SlowItems.registerSlowTool(
    Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "string_weaving"),
    SlowTool.config()
        .itemOutput(Items.WHITE_WOOL)
        .useTime(30),
    new Item.Properties()
        .stacksTo(1)
);
```

SlowTools should usually stack to 1.
</details>

<details>
<summary>Optional: making your own helper method</summary>

You don't need your own helper method anymore, but you can still make one if you like having a shorter local method in your `ModItems` class.

For example:

```java
private static SlowTool registerSlowTool(String path, SlowTool.SlowToolConfig config) {
    ResourceKey<Item> key = ResourceKey.create(
        Registries.ITEM,
        Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, path)
    );

    // You can place additional item properties here
    SlowTool item = new SlowTool(
        config,
        new Item.Properties()
            .stacksTo(1)
            .setId(key)
    );

    return Registry.register(
        BuiltInRegistries.ITEM,
        key,
        item
    );
}
```

Then your registrations can be:

```java
public static final SlowTool STRING_WEAVING = registerSlowTool(
    "string_weaving",
    SlowTool.config()
        .itemOutput(Items.WHITE_WOOL)
        .itemOutput(Items.STICK, 2)
        .useTime(30)
        .addToCreative()
);
```

This is mostly personal preference.

If you want more control over how your SlowTool item is registered, or you want every SlowTool in your mod to share the same extra item settings, a small helper like this can still be nice.

</details>

**Note:** Slowcraft sets up the item's progress bar from the config, so don't manually add `minecraft:damage` or `minecraft:max_damage` to recipe results for Java-driven SlowTools.

## Configuration Fields

| Field | Required | Description |
| --- | :---: | --- |
| `.itemOutput(Item)` | Yes | Adds an output item |
| `.itemOutput(Item, int)` | -- | Adds an output item with a custom count |
| `.useTime(int)` | Yes | Sets the crafting time in seconds |
| `.usageSound(SoundEvent)` | No | Changes the sound played while crafting |
| `.finishSound(SoundEvent)` | No | Changes the sound played when crafting finishes |
| `.excludeFromJEI()` | No | Hides the item from JEI |
| `.addToCreative()` | No | Adds the item to Slowcraft's creative tab |

### `.itemOutput(Item)`

`itemOutput` accepts an Item and turns it into an ItemStack to be given to the player when the craft finishes.

Example:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT)
    .useTime(30)
```
This example gives the player 1 Iron Ingot

You can also provide a count:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT, 8)
    .useTime(30)
```
This example gives the player 8 Iron Ingots.

A SlowTool must have at least one output, and can have up to four:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT, 4)
    .itemOutput(Items.STICK, 2)
    .itemOutput(Items.DIAMOND)
    .itemOutput(Items.DIRT, 64)
    .useTime(30)
```
This example gives the player 4 Iron Ingots, 2 Sticks, a Diamond and 64 Dirt.

### `.useTime(int)`

`useTime` is how long the SlowTool takes to finish, in seconds:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT, 8)
    .useTime(30)
```
This example takes 30 seconds to complete.

SlowTools progress every 4 ticks, which is about 5 times per second. You don't need to think about that while writing configs, but it's why the progress bar moves more smoothly than once per second.

`useTime` must be at least `1`.

### `.usageSound(SoundEvent)` & `.finishSound(SoundEvent)`

These fields change the sounds the SlowTool plays while being used.

```java
SlowTool.config()
    .itemOutput(Items.WHITE_WOOL)
    .useTime(30)
    .usageSound(SoundEvents.UI_LOOM_SELECT_PATTERN)
    .finishSound(SoundEvents.FIRECHARGE_USE)
```

If you don't provide sounds, Slowcraft uses:

| Field | Default |
| --- | --- |
| `.usageSound(...)` | `SoundEvents.BRUSH_GENERIC` |
| `.finishSound(...)` | `SoundEvents.BUBBLE_POP` |

If you pass `null`, Slowcraft treats it as an empty sound instead of crashing.

### `.addToCreative()`

Java-driven SlowTools are not added to Slowcraft's creative tab by default.

If you want one to show up there, add:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT)
    .useTime(30)
    .addToCreative()
```

You can leave this out if your mod already adds the item to its own creative tab.

This is mostly for people who don't have a creative tab in their mod, or who want to keep their SlowTools together in Slowcraft's tab.

### `.excludeFromJEI()`

Slowcraft adds a JEI recipe category for SlowTools when JEI is installed.

If you don't want a Java-driven SlowTool to show up there, add:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT)
    .useTime(30)
    .excludeFromJEI()
```

This setting does nothing if JEI isn't installed.

## Item assets

Since a Java-driven SlowTool is a normal registered item, it needs the [same resources as a regular item.](https://docs.fabricmc.net/develop/items/first-item#adding-a-client-item-texture-and-model)

## Recipes

Java-driven SlowTools can be used as recipe results like normal items.

Just don't add `minecraft:damage` or `minecraft:max_damage` to the recipe result. Slowcraft sets up the progress bar from the Java config.

## Next Step

You're done!

If you want to see how Slowcraft handles commands, JEI, the creative tab, and grindstone behavior, this page may be useful:

- [Commands and Integrations](https://github.com/nibbyy/Slowcraft/wiki/Commands%E2%80%90and%E2%80%90Integrations)
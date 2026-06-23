# Java-Driven SlowTools

**Note:** This method is being reworked.

Java-driven SlowTools are normal registered items extended with Slowcraft's `SlowTool` class. They're created and registered in a similar manner to Items in Fabric.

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

Similarly to [registering an item in Fabric](https://docs.fabricmc.net/develop/items/first-item), we'll need to create a registration helper method to register our SlowTools.

Add this helper method to your `ModItems` class (in Fabric's example):
```java
private static SlowTool registerSlowTool(String path, SlowTool.SlowToolConfig config) {
    ResourceKey<Item> key = ResourceKey.create(Registries.ITEM, Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, path));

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

**Note:** Just like in Fabric, replace `ExampleMod.MOD_ID` with your mod's namespace.

Now we can register new SlowTools with the helper method, similarly to registering a new Item. Feed the SlowTool the configuration `SlowTool.config()`, along with any fields you'd like to add to the item. Explanations and examples of these fields are explained below.

Basic Example:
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

## Configuration Fields

| Field | Required | Description |
| --- | :---: | --- |
| `.itemOutput(Item, int)` | Yes | Adds an output item |
| `.useTime(int)` | Yes | Sets the crafting time in seconds |
| `.usageSound(SoundEvent)` | No | Changes the sound played while crafting |
| `.finishSound(SoundEvent)` | No | Changes the sound played when crafting finishes |
| `.excludeFromJEI()` | No | Hides the item from JEI |
| `.addToCreative()` | No | Adds the item to Slowcraft's creative tab |

### `.itemOutput(Item)`

`itemOutput` accepts an Item and turns it into an ItemStack to be given to the player.

Example:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT)
    .useTime(30)
```
This example gives the player 1 Iron Ingot

This field accepts any Item, and can also be fed an additional parameter (int) for the amount of the Item to give the player. When only supplying an Item, Slowcraft defaults to giving one of that item.

Example:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT, 8)
    .useTime(30)
```
This example gives the player 8 Iron Ingots

You can supply up to 4 `.itemOutput()` fields, and must supply at least one. Providing more than 4 throws an illegal exception.

Example:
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

`useTime` is a number (int), and is the amount of seconds it takes for a SlowTool to be finished. SlowTools progress every 4 server ticks, about 5 times per second - this means it technically has a lower limit than a standard `int` (around 500 million), but it also means the SlowTool's progress ticks more than just every second, despite this field using seconds.

Example:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT, 8)
    .useTime(30)
```
This example would take the player 30 seconds to complete.

### `.usageSound(SoundEvent)` & `.finishSound(SoundEvent)`

These fields tells the tool which SoundEvent to play occasionally while crafting and when finished crafting, respectively.

Example:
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
| `.usageSound` | `SoundEvents.BRUSH_GENERIC` |
| `.finishSound` | `SoundEvents.BUBBLE_POP` |

### `.addToCreative()`

Java-driven SlowTools aren't added to Slowcraft's creative tab by default. To add one to it, you can add this field to the SlowTool's config.

Example:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT)
    .useTime(30)
    .addToCreative()
```

You can leave this out if your mod already adds the item to its own creative tab. This is mostly for people who don't have a creative tab in their mod, or want to separate SlowTools into Slowcraft's creative tab.

### `.excludeFromJEI()`

Slowcrafts add a JEI recipe category for displaying the outputs and time it takes to complete the craft. SlowTools can be excluded from this by feeding this field into its config.

Example:
```java
SlowTool.config()
    .itemOutput(Items.IRON_INGOT)
    .useTime(30)
    .excludeFromJEI()
```

This setting does nothing if JEI isn't installed.

## Item assets

Since a Java-driven SlowTool is a normal registered item, it needs the [same resources as a regular item.](https://docs.fabricmc.net/develop/items/first-item#adding-a-client-item-texture-and-model)

**Important:** Don't add `minecraft:damage` or `minecraft:max_damage` to recipe results of SlowTools. Slowcraft sets up the item's progress bar from its Java configuration.
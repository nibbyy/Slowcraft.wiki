## A list of tutorial pages for older Slowcraft versions

<details>
  <summary>26.1.2 -- v0.4</summary>
Making Slow Tools is easy! ... But it isn't data-driven, you'll need to implement Slowcraft into your mod.

For the time being, use [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to add Slowcraft as a dependency to your project.

The SlowTool Class extends the Item Class, and can be made similarly to [creating an Item in Fabric](https://docs.fabricmc.net/develop/items/first-item), but instead of registering a new Item, you create a SlowTool and feed it a small config.

Here's a simple example:

	public static final SlowTool ITEM_NAME = register("item_name", properties -> new SlowTool(

		SlowTool.config()

			.itemOutput(Item, int)

			.useTime(int)

			.usageSound(SoundEvent)

			.finishSound(SoundEvent)

			.excludeFromJEI,

		properties

	), new Item.Properties());

<table>
  <tr>
    <th>Parameter</th>
    <th>Information</th>
    <th>Required</th>
  </tr>
  <tr>
    <td>.itemOutput(Item, int)</td>
    <td>The Item to give the player when the Craft is finished; int is an optional amount of the Item to give. It can accept up to 4 .itemOutput fields, but requires at least one.</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>.useTime(int)</td>
    <td>The amount of seconds it takes for the item to finish Crafting the Slow Tool</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>.usageSound(SoundEvent)</td>
    <td>The sound to play incrementally as the player holds right click (Crafts). Default SoundEvent is SoundEvents.BRUSH_GENERIC</td>
    <td>No</td>
  </tr>
  <tr>
    <td>.finishSound(SoundEvent)</td>
    <td>The sound to play when the player finishes the Craft. Default SoundEvent is SoundEvents.BUBBLE_POP</td>
    <td>No</td>
  </tr>
  <tr>
    <td>.excludeFromJEI</td>
    <td>Excludes this Slowtool from being added to the JEI Progressive Crafting recipe category; does nothing if JEI is not installed.</td>
    <td>No</td>
  </tr>
</table>

**Note:** As of 0.4, Slowtools may only have at most 4 .itemOutput's

### Examples

SlowTools only require two parameters: the Item to give the player, and the amount of time it takes to finish it. A SlowTool can be as simple as:

<img width="434" height="227" alt="Simple SlowTool" src="https://github.com/user-attachments/assets/a544adcf-4b41-4996-b05c-02d4263cf3f2"/>

In this example, we create the "rubbing_sticks" Item exactly like registering an Item in Fabric, but instead of registering an Item we register a SlowTool and feed it the config:

	.itemOutput(Items.IRON_INGOT) // Says to give the player a Diamond when finished

	.useTime(30), // Says it'll take 30 seconds to complete

The constructor will assume default values for parameters not provided, as explained in the table above

SlowTools have more functionality, however, here's an example of a SlowTool using more parameters:

<img width="581" height="319" alt="Complex Slowtool" src="https://github.com/user-attachments/assets/f18ef9ee-fd96-4acd-9e69-de2a663bcdcb" />

	.itemOutput(Items.IRON_INGOT, 8) // Says to give 8 Iron Ingots

	.itemOutput(Items.STICK, 2) // Second item output

	.itemOutput(Items.DIAMOND) // Third item output, constructor assumes to give only 1

	.itemUses(50)

	.usageSound(SoundEvents.UI_LOOM_SELECT_PATTERN) // Says to play this sound incrementally as the player uses the item

	.finishSound(SoundEvents.FIRECHARGE_USE) // Says to play this sound sound when the player finishes


Otherwise, SlowTools can be manipulated in a similar manner to Items

**Note:** When creating a recipe for a SlowTool, do not include damage or max_damage values. Those are determined by the SlowTool item registration above.

</details>

<details>
  <summary>26.1.2 -- v0.3</summary>
Making Slow Tools is easy! ... But it isn't data-driven, you'll need to implement Slowcraft into your mod.

For the time being, use [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to add Slowcraft as a dependency to your project.

The SlowTool Class extends the Item Class, and can be made similarly to [creating an Item in Fabric](https://docs.fabricmc.net/develop/items/first-item), but instead of registering a new Item, you create a SlowTool and feed it a small config.

Here's a simple example:

	public static final Item ITEM_NAME = register("item_name", properties -> new SlowTool(

		SlowTool.config()

			.itemOutput(Item, int)

			.useTime(int)

			.usageSound(SoundEvent)

			.finishSound(SoundEvent),

		properties

	), new Item.Properties());

<table>
  <tr>
    <th>Parameter</th>
    <th>Information</th>
    <th>Required</th>
  </tr>
  <tr>
    <td>.itemOutput(Item, int)</td>
    <td>The Item to give the player when the Craft is finished; int is an optional amount of the Item to give. It can accept up to 4 .itemOutput fields, but requires at least one.</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>.useTime(int)</td>
    <td>The amount of seconds it takes for the item to finish Crafting the Slow Tool</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>.usageSound(SoundEvent)</td>
    <td>The sound to play incrementally as the player holds right click (Crafts). Default SoundEvent is SoundEvents.BRUSH_GENERIC</td>
    <td>No</td>
  </tr>
  <tr>
    <td>.finishSound(SoundEvent)</td>
    <td>The sound to play when the player finishes the Craft. Default SoundEvent is SoundEvents.BUBBLE_POP</td>
    <td>No</td>
  </tr>
</table>

### Examples

SlowTools only require two parameters: the Item to give the player, and the amount of time it takes to finish it. A SlowTool can be as simple as:

<img width="434" height="227" alt="Simple SlowTool" src="https://github.com/user-attachments/assets/a544adcf-4b41-4996-b05c-02d4263cf3f2"/>

In this example, we create the "rubbing_sticks" Item exactly like registering an Item in Fabric, but instead of registering an Item we register a SlowTool and feed it the config:

	.itemOutput(Items.IRON_INGOT) // Says to give the player a Diamond when finished

	.useTime(30), // Says it'll take 30 seconds to complete

The constructor will assume default values for parameters not provided, as explained in the table above

SlowTools have more functionality, however, here's an example of a SlowTool using more parameters:

<img width="581" height="319" alt="Complex Slowtool" src="https://github.com/user-attachments/assets/f18ef9ee-fd96-4acd-9e69-de2a663bcdcb" />

	.itemOutput(Items.IRON_INGOT, 8) // Says to give 8 Iron Ingots

	.itemOutput(Items.STICK, 2) // Second item output

	.itemOutput(Items.DIAMOND) // Third item output, constructor assumes to give only 1

	.itemUses(50)

	.usageSound(SoundEvents.UI_LOOM_SELECT_PATTERN) // Says to play this sound incrementally as the player uses the item

	.finishSound(SoundEvents.FIRECHARGE_USE) // Says to play this sound sound when the player finishes


Otherwise, SlowTools can be manipulated in a similar manner to Items

**Note:** When creating a recipe for a SlowTool, do not include damage or max_damage values. Those are determined by the SlowTool item registration above.

</details>

<details>
  <summary>26.1.2 -- v0.2</summary>

Making Slow Tools is easy! ... But it isn't data-driven, you'll need to implement Slowcraft into your mod.

For the time being, use [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to add Slowcraft as a dependency to your project.

The SlowTool Class extends the Item Class, and can be made similarly to [creating an Item in Fabric](https://docs.fabricmc.net/develop/items/first-item), but instead of registering a new Item, you create a SlowTool and feed it a small config.

Here's a simple example:

	public static final Item ITEM_NAME = register("item_name", properties -> new SlowTool(

		SlowTool.config()

			.itemOutput(Item, int)

			.itemUses(int)

			.usageSound(SoundEvent)

			.finishSound(SoundEvent)

			.returnItem(Item, int),

		properties

	), new Item.Properties());

<table>
  <tr>
    <th>Parameter</th>
    <th>Information</th>
    <th>Required</th>
  </tr>
  <tr>
    <td>.itemOutput(Item, int)</td>
    <td>The Item to give the player when the Craft is finished; int is an optional amount of the Item to give</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>.itemUses(int)</td>
    <td>The amount of uses it takes for the item to finish Crafting. Slow Tools progress at a rate of tps % 5, about 4 times per second, so an itemUses of 240 will require 60 seconds to finish</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>.usageSound(SoundEvent)</td>
    <td>The sound to play incrementally as the player holds right click (Crafts). Default SoundEvent is SoundEvents.BRUSH_GENERIC</td>
    <td>No</td>
  </tr>
  <tr>
    <td>.finishSound(SoundEvent)</td>
    <td>The sound to play when the player finishes the Craft. Default SoundEvent is SoundEvents.BUBBLE_POP</td>
    <td>No</td>
  </tr>
  <tr>
    <td>.returnItem(Item, int)</td>
    <td>An optional item to give to the player as well when the item is finished. Intended to be used to return tools when finished; int is an optional amount of the item to return to the player</td>
    <td>No</td>
  </tr>
</table>

### Examples

SlowTools only require two parameters: the Item to give the player, and the amount of uses (time) it takes to finish it. A SlowTool can be as simple as:

<img width="435" height="227" alt="image" src="https://github.com/user-attachments/assets/840ab63b-160a-428c-8d96-c61b0a45bb48" />

In this example, we create the "rubbing_sticks" Item exactly like registering an Item in Fabric, but instead of registering an Item we register a SlowTool and feed it the config:

	.itemOutput(Items.DIAMOND) // Says to give the player a Diamond when finished

	.itemUses(50), // Says it'll take 50 'uses' to complete -- roughly 12 seconds

The constructor will assume default values for parameters not provided, as explained in the table above

SlowTools have more functionality, however, here's an example of a SlowTool using all possible parameters:

<img width="529" height="297" alt="image" src="https://github.com/user-attachments/assets/88b9f3ff-f96d-4ab6-a3cd-bbe0697b8508" />

	.itemOutput(Items.DIAMOND, 8) // Says to give 8 Diamonds to the player when finished

	.itemUses(50)

	.usageSound(SoundEvents.SAND_HIT) // Says to play the SAND_HIT sound incrementally as the player uses the item

	.finishSound(SoundEvents.CRAFTER_CRAFT) // Says to play the CRAFTER_CRAFT sound when the player finishes

	.returnItem(Items.STICK, 2), // Says to additionally give the player 2 sticks when finished


Otherwise, SlowTools can be manipulated in a similar manner to Items

**Note:** When creating a recipe for a SlowTool, do not include damage or max_damage values. Those are determined by the SlowTool item registration above.


</details>

<details> 
  <summary>1.21.1 -- v0.1 (Old)</summary>
This version of the mod is old

Minecraft version: 1.21.1

Making Slow Tools is easy! ... But it isn't data-driven, you'll need to implement Slowcraft into your mod.

For the time being, use [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to add Slowcraft as a dependency to your project.

The `SlowTool` Class extends `ToolItem`, so making a new one is as easy as making a typical `ToolItem` plus a few extra constructor parameters and one component in the item's recipe.

Here's an example of a Slow Tool Class:

![Slow Tool  Class Example](https://i.imgur.com/j356jvD.png)

- Parameter 1 is the output of the craft as `ItemConvertible` via `itemOutput`
- Parameter 2 is the maximum durability of the item (how long it will take to craft) as `int` via `itemUses`. Slow Tools progress at a rate of `tps % 5`, about 4 times per second, so an `itemUses` of 240 will require 60 seconds to finish.
- Parameter 3 is the sound played as the player crafts the item as `SoundEvent` via `usageSound`
- Parameter 4 is the sound played when the craft is finished as `SoundEvent` via `finishSound`
- Parameter 5 is the typical `Item.Settings()` section, where standard item settings can be applied

Additionally, when constructing the recipe for Slow Tools, they require a `component` of  `minecraft:damage` set to the same value as their `itemUses` (durability). The easiest way to do this is to simply add the component to the recipe's JSON, set to the same value:

![Recipe Example](https://i.imgur.com/iCg6tNQ.png)

**!The `minecraft:damage` value must be the same as your item's itemUses (Parameter 2 above)!**

If you're generating your recipes via code, you'll have to add the component to your output.

Drawbacks?
- Slow Tools require a Material to function, hard-set to SlowMaterial in the SlowTool Class constructor
- Requires manually setting the damage component through recipe definition
</details>
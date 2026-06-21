# Commands and Integrations

Slowcraft includes a few commands which you may find useful.

### `/slowcraft list`

This command prints two lists, one lists all data-driven SlowTools and lists all java-driven ones.

**Note:** May be useful for data/modpack authors to find their data-driven SlowTool definition ID's.

The command only displays information and doesn't require operator permissions.

### `/slowcraft give` - for Data-driven SlowTools

To simplify giving yourself a data-driven SlowTool, you can use `/slowcraft give` to give yourself one, like below:

```text
/slowcraft give examplemod:string_weaving
```

To give it to someone else:

```text
/slowcraft give examplemod:string_weaving PlayerName
```

The command suggests loaded definition IDs as you type.

**Note:** Data-driven SlowTools can also be found in the Slowcraft Creative tab, unless excluded.

### Using `/give`

You can also create data-driven SlowTools with the regular `/give` command:

```text
/give @s slowcraft:slowtool[slowcraft:slow_tool='examplemod:string_weaving']
```

## Creative tab

Data-driven SlowTools are added to Slowcraft's creative tab unless their definition contains:

```json
{
  "exclude_from_creative": true
}
```

Java-driven SlowTools are only added to Slowcraft's Creative tab when their config includes:

```java
.addToCreative()
```

## IDE Integration

Slowcraft includes a JSON schema for auto-completion of SlowTool definition .json's (datapack/modpack authors).

Information on it, and installation instructions, can be found [here](https://github.com/nibbyy/Slowcraft/releases/tag/JSON-Schema).

## JEI integration

When JEI is installed, Slowcraft:

- Adds a Progressive Crafting recipe category
- Shows each SlowTool's outputs and crafting time
- Adds loaded data-driven SlowTools automatically
- Adds Java-driven SlowTools unless they use `.excludeFromJEI()`
- Gives each visible SlowTool an Information page
- Shows `damage_tool_shapeless` recipes in the crafting category

## Grindstone Mixin

SlowTools use their durability bars to store crafting progress, so letting a grindstone repair them would cause problems. Slowcraft prevents both data-driven and Java-driven SlowTools from being placed in a grindstone with a simple Mixin.

<details>
<summary>Mixin Technical Information</summary>

`GrindstoneMenuMixin.java` is a Mixin for the vanilla `GrindstoneMenu.class`

It `Inject`s at the top of method `computeResult()`, and calls the `isSlowTool()` method to check if the item being placed in the Grindstone is a SlowTool

If it is, the item (SlowTool) cannot be used in the Grindstone

```java
@Mixin(GrindstoneMenu.class)
public class GrindstoneMenuMixin {
	@Inject (method = "computeResult", at = @At ("HEAD"), cancellable = true)
	private void slowcraft$preventSlowToolGrinding(ItemStack input, ItemStack additional, CallbackInfoReturnable<ItemStack> cir) {
		if (isSlowTool(input)|| isSlowTool(additional)) {
			cir.setReturnValue(ItemStack.EMPTY);
		}
	}

	@Unique
	private static boolean isSlowTool(ItemStack stack) {
		return stack.getItem() instanceof SlowTool || stack.has(SlowComponents.SLOW_TOOL);
	}
}
```

</details>
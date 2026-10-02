Under development: will include in-depth details for all functionality of the mod.

## Recipes

It's recommended to use [Roughly Enough Items (REI)](https://modrinth.com/mod/rei), [Just Enough Items (JEI)](https://modrinth.com/mod/jei), or [EMI](https://modrinth.com/mod/emi) to view recipes.

## Configuration

You can configure how Totally Lit interacts with your world by modifying the provided `totally_lit.json5` file located in the config directory of your game directory. It'll look something like:

```json5
{
	"itemEntitiesExtinguishWhenSubmerged": true,
	"itemsCanExtinguishInPlayerInventory": true,
	"replaceWithUnlitVariantsInContainers": false,
	"fireAspectIgnitesUnlitVariants": true,
	"caretakerCheckRadius": 16,
	"campfires": {
		"burnDuration": 12000,
		"defaultLitStateWhenPlaced": false,
		"extinguishInRainChance": 0.0,
		"extinguishOverTime": true
	},
    // ...
	"torches": {
		"burnDuration": 16000,
		"extinguishInRainChance": 0.25,
		"extinguishOverTime": true
	}
}
```

If you're not comfortable editing JSON files, don't worry. You can change the settings via the settings page provided when Mod Menu is installed:

<img max-width="938" max-height="592" alt="image" src="https://github.com/user-attachments/assets/7f7539ce-b404-4baa-a776-73bcb7ae9221" />

### Tags

A lot of Totally Lit's customization comes from Minecraft's built-in powerful tag system. This will require knowledge of JSON and making basic datapacks.

#### `#*_igniter_items`

Items which can ignite unlit blocks. Damageable items will take 1 damage, such as flint and steel or weapons enchanted with fire aspect.

- `#campfire_igniter_items`
- `#jack_o_lantern_igniter_items`
- `#lantern_igniter_items`
- `#torch_igniter_items`

#### `#*_igniter_blocks`

Blocks which can ignite unlit items. These include blocks such as fire, lava cauldrons, magma blocks, and torches depending on the tag.

- `#lantern_igniter_blocks`
- `#torch_igniter_blocks`

#### `#torch_igniter_fluids`

Fluids that can ignite unlit torch items. By default it only includes lava and flowing lava.

#### `#caretakers`

These are entity types that Totally Lit checks for when attempting to extinguish lit blocks.
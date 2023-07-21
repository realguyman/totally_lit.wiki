Some of Minecraft's light sources will extinguish under various conditions.

## Goals & Design Choices

Totally Lit is designed to fit into Minecraft's lore as closely as possible, while providing a more challenging early game experience and encouraging players to use powered, magical, and bioluminescent light sources.

Other goals:
- Provide vigorous testing methods to prevent bugs from getting published.
- Integrate with mods to provide the best user experience, such as Mod Menu, REI/JEI/EMI, and Patchouli.
- Expose APIs for modders to add extinguishable light sources.

## Features

- Candles and torches will extinguish when rained on.
- Campfires, candles, jack o'lanterns, lanterns, and torches will extinguish over time.
- Bring unlit torches to life during your adventures with fire, lava (flowing, standing, or even in a cauldron!), or flint and steel.
- Wading, swimming, fully submerging in water, or getting rained on can cause jack o'lanterns, lanterns, and torches to extinguish.
- Configurable through files or an easy-to-use menu provided by integration with [Mod Menu](https://modrinth.com/mod/modmenu).
- API for other mod authors to easily add support for Totally Lit.
- Glowstone lanterns and torches for mid/late-game which are waterproof and never die out.

## Installation

Drop the appropriate `totally_lit-*.jar` into your Minecraft's `mods` folder.

### Requirements

- [Fabric Loader](https://fabricmc.net/)
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [owo-lib](https://modrinth.com/mod/owo-lib)
- [Mod Menu](https://modrinth.com/mod/modmenu) (optional, for GUI settings menu)

### Downloads

Officially available at [GitHub](https://github.com/realguyman/totally_lit/releases), [Modrinth](https://modrinth.com/mod/totally-lit), and [CurseForge](https://www.curseforge.com/minecraft/mc-mods/totally-lit).

## Supported Versions

Currently only the latest version of Totally Lit is supported, which targets the latest version of Minecraft. Once Totally Lit has left the development stage (`0.x.x`) into stable stage (`1.x.x`) multiple versions of Minecraft (E.g. 1.16.5, 1.18.2, 1.19.4, ...) will be supported.

## Known Issues

You can find all problems and proposals on GitHub's [issue tracker](https://github.com/realguyman/totally_lit/issues).

## Compatibility

### [Lithium](https://modrinth.com/mod/lithium)

Campfires will not function properly without disabling the optimizations for campfires. Ensure `lithium.properties` config file contains the following:
```
mixin.world.block_entity_ticking.sleeping.campfire=false
```

**NOTE:** No longer needed as of 0.13.1, which includes the override to fix the campfire functionality.

## FAQ

### Will you port Totally Lit to Forge?

Consider using [Realistic Torches](https://www.curseforge.com/minecraft/mc-mods/realistic-torches), because I have no plans to develop or maintain a port for Forge.

### Why don't items extinguish over time in inventories?

I have yet to find a method to do so without creating an unpleasant experience. For example: [Hardcore Torches](https://modrinth.com/mod/hardcore-torches) (a similar mod) fills your inventory with stacks of single torches, preventing players from carrying much in their inventory. This is because of NBT data being different for each torch (the time a torch has spent burning).

### What's the difference between this mod and [Fading](https://modrinth.com/mod/fading)?

Fading is no longer maintained or updated, and it does not have nearly as many features as Totally Lit does.

### Did you copy Fading or Hardcore Torches?

No copy-pasta here. I wrote all of the code and made the textures myself.

### Can I put your mod in my modpack?

Yes.

### Where do I report bugs or incompatibilities with other mods?

Report them on the [issue tracker](https://github.com/realguyman/totally_lit/issues/new).

### Where do I suggest features or integrations with other mods?

[Open a GitHub discussion](https://github.com/realguyman/totally_lit/discussions/new?category=ideas) in the Ideas category.

### I have a question that isn't answered here, where can I ask you something?

[Open a GitHub discussion](https://github.com/realguyman/totally_lit/discussions/new?category=q-a) in the Q&A category.
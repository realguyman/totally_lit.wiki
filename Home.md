## 🛠️ Installation

Drop the appropriate `totally_lit-*.jar` into your Minecraft's `mods` folder.

### 📦 Requirements

- [Fabric Loader](https://fabricmc.net/)
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [owo-lib](https://modrinth.com/mod/owo-lib)
- [Mod Menu](https://modrinth.com/mod/modmenu) (optional, for GUI settings menu)
- **MUST be installed on both client(s) and server(s).**

### 📥 Downloads

Officially available at [CurseForge](https://www.curseforge.com/minecraft/mc-mods/totally-lit), [Modrinth](https://modrinth.com/mod/totally-lit), and [GitHub](https://github.com/realguyman/totally_lit).

## 🚀 Support Policy

Minecraft        | Fabric                          | NeoForge
---              | ---                             | ---
1.21.4           | ✅ Supported                    | 🚫 Unavailable
1.21.2 - 1.21.3  | ⚠️ Deprecated                   | 🚫 Unavailable
1.21.1           | ✅ Supported                    | 🚫 Unavailable
1.20.2 - 1.21.0  | ⚠️ Deprecated                   | 🚫 Unavailable
1.20.1           | ❄️ Long-Term Support (LTS)      | 🚫 Unavailable
1.19.3 - 1.20.0  | ⚠️ Deprecated                   | 🚫 Unavailable
1.19.2           | ❄️ Long-Term Support (LTS)      | 🚫 Unavailable
older            | ⚠️ Deprecated OR 🚫 Unavailable | 🚫 Unavailable

### ✅ Supported

Officially supported; will receive updates for new features, improvements, and fixes.

### ❄️ Long-Term Support (LTS)
Officially supported; will only receive updates for fixes.

### ⚠️ Deprecated
Officially not supported; will not receive updates.

### 🚫 Unavailable
There are no downloads available for these versions.

## ⛔ Compatibility

Should work with most mods that don't modify torches, lanterns, campfires, candles, and jack o' lanterns in an intrusive way.

### [Hardcore Torches](https://www.curseforge.com/minecraft/mc-mods/hardcore-torches)

*Pick one.* No support is provided for launching or otherwise playing with Hardcore Torches and Totally Lit installed.

## 🛣️ Roadmap

- [ ] Finish wiki.
- [ ] Add events for developers.
- [ ] Extend inventory behaviours to mobs.
- [ ] Integrate [Jade tooltips](https://modrinth.com/mod/jade).
- [ ] Attach to Villager and Allay AI brains to ignite unlit torches, lanterns, jack 'o lanterns, and campfires in a fun way.

## 💭 Design Choices

Totally Lit is designed to fit into Minecraft's lore as closely as possible, while providing a more challenging early game experience and encouraging players to use powered, magical, and bio-luminescence light sources. Does not replace Minecraft's torches, lanterns, jack o' lanterns, candles, or campfires to maintain maximum compatibility with mods, resourcepacks, and datapacks.

**NOTE:** Still requires overwriting the recipes for torches, lanterns, and jack o' lanterns even though advancements, blockstates, models, and textures are left alone. *Should* be a non-issue as most mods don't modify these recipes.

### 🪨 Stability

The project implements automated tests using Minecraft's gametest framework to help prevent bugs from sneaking into releases. Over time more and more tests will be implemented to increase stability. In addition to gametests, the project also uses Fabric API's data generation for JSON files to help prevent broken blockstates, models, etc. This allows for quicker updates and porting to newer and older versions of Minecraft with confidence of stability.

### 🧩 Integration

An easy to use API is available for developers to integrate support for Totally Lit with other mods that add torches, lanterns, and jack o' lanterns. Need help? Take a look at the [Developers wiki page](https://github.com/realguyman/totally_lit/wiki/Developers) for documentation and guides on integrating with mods, datapacks, and resourcepacks.

### 🫂 Community

Released under [GNU Lesser General Public License v3.0 or later](https://spdx.org/licenses/LGPL-3.0-or-later.html), allowing for other developers to pick up the project while forcing them to keep the project open source for the betterment of the Minecraft community.

## 💬 FAQ

### May I put your mod in my modpack?

Yes, you do not need to ask me; Totally Lit is made for the community, and *always* will be.

### Will you port Totally Lit to Forge or NeoForge?

Consider using [Realistic Torches](https://www.curseforge.com/minecraft/mc-mods/realistic-torches), because I have no plans to develop or maintain a port for Forge or NeoForge, *for the time being*.

### Where do I report bugs or incompatibilities with other mods?

Report them on the [issue tracker](https://github.com/realguyman/totally_lit/issues/new).

### Where do I suggest features or integrations with other mods?

[Open a GitHub discussion](https://github.com/realguyman/totally_lit/discussions/new?category=ideas) in the Ideas category.

### I have a question that isn't answered here, where can I ask you something?

[Open a GitHub discussion](https://github.com/realguyman/totally_lit/discussions/new?category=q-a) in the Q&A category.
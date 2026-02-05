## Info
Showbiz uses both a datapack and a resourcepack to define new bots, props, and all sorts.

You don't need to bundle these inside a mod, but that does allow for more easy distribution on platforms such as Modrinth.

## Basic pack setup
1. Make a datapack and a resourcepack for your addon
2. Inside your pack ID folder, make a folder called `showbiz` _(so it's for example `mypack/showbiz/`)_

> [!NOTE]
> For the sake of clarity, paths showcased below will start with `assets:` to make it clear I'm referring to paths inside your resourcepack, and `data:` to refer to paths in your datapack.

## Bots
Inside your datapack:
1. Create an addon definition file _(`data:mypack/showbiz/showbiz.addon.toml`)_
2. There is no toml scheme yet so, just copy and modify the block below into that file:
   ```toml
   [addon]
   id = "mypack"
   name = "My pack!"
   authors = ["Beach Bear fan 123"]
   version = "1.0.0"
   description = '''
    Adds a thousand variations of Beach Bear (real)
   '''
   format = 1
   ```
3. Create a bot definition file _(`data:mypack/showbiz/bots.toml`)_
   ```toml
   [beach_bear_472]
   name = "Beach Bear (472)"
   authors = ["Beach Bear fan 123"]
   accepts.rockafire = true
   accepts.fnaf1 = true

   # [..] - other bots listed in this file as well
   ```

Inside your resource pack:
1. You'd first need a model, which you'll make using Blockbench with the GeckoLib plugin and use the GeckoLib Animated Model format.
2. Make a folder with your bot's ID _(`beach_bear_472` in our case)_ inside `assets:mypack/showbiz/bots/`
3. Make the following folders inside: `models`, `textures`. Then drag your model and texture(s) in respectively _(the `*.geo.json` for the model, etc)_
4. Make an `assets.toml`
   ```toml
   [variants.default]
   texture = "beach_bear_472"
   ```
4. Make a `bitmap.bits` file and define all of the "bit to movement" translations there.
   - I HIGHLY encourage you to use the [VSCode extension I developed](https://marketplace.visualstudio.com/items?itemName=FlooferLand.showbiz) for this, as it provides autocompletion and some error highlighting.
   - An example bits file is available [here](https://github.com/FlooferLand/showbiz/blob/main/src/main/resources/assets/showbiz/showbiz/bots/billy_bob/bitmap.bits) _(or browse this mod's repository and look inside `src/main/resources/assets/showbiz/showbiz/*`)_

This is what your resource pack hierarchy should look like for a bot whose ID is `billy_bob`:
<img width="333" height="277" alt="image" src="https://github.com/user-attachments/assets/d85c6236-8401-4c0b-bfaf-13e1f1cf9a33" />


> [!WARNING]
> Addon creation is still somewhat undocumented. <br/>
> Consider joining our [Discord server](https://discord.gg/K7r6uHT6Xd) for support!
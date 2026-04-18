## Info
Showbiz uses a plain old datapack and a resourcepack to define new bots, props, and all sorts. <br/>
You just create a resourcepack in your Minecraft instance's resourcepacks folder, and a datapack in a world folder. <br/>

If you're new to resourcepacks or datapacks, see these wiki pages:
- [Creating a resourcepack _(Minecraft wiki)_](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack#Creating_a_resource_pack)
- [Creating a datapack _(Minecraft wiki)_](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack#Setting_up_your_data_pack)

If you struggle or need help, look through this mod's [data](https://github.com/FlooferLand/showbiz/tree/main/src/main/resources/data/showbiz) and [assets](https://github.com/FlooferLand/showbiz/tree/main/src/main/resources/assets/showbiz) folders, as this mod's built-in bots are in themselves an addon that's just packaged inside the mod! <br/>
These folders mirror the same data/assets folders that are present in datapacks and resourcepacks.

If you're already stuck or confused, I can't help any further, please research these things yourself as they're well-documented Minecraft vanilla features! <br/>
Ex: ["how to make a Minecraft 1.21 datapack"](https://letmegooglethat.com/?q=how+to+make+a+Minecraft+1.21+datapack),
["how to make a Minecraft 1.21 resourcepack"](https://letmegooglethat.com/?q=how+to+make+a+Minecraft+1.21+resourcepack)

> [!NOTE]
> We have a template project that skips over a lot of this setup and makes it more convenient to package mods!
> 
> See https://github.com/FlooferLand/showbiz-addon-template

## Basic pack setup
1. Make a datapack and a resourcepack for your addon
   - _For easier distribution on platforms like Modrinth, you'll usually bundle these inside a mod, or a 2-in-1 resourcepack / datapack._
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
1. Make a model by following the [modeling guide](https://github.com/FlooferLand/showbiz/wiki/Bot-models).
2. Make a folder with your bot's ID _(`beach_bear_472` in our case)_ inside `assets:mypack/showbiz/bots/`
3. Make the following folders inside: `models`, `textures`. Then drag your model and texture(s) in respectively _(the `*.geo.json` for the model, etc)_
4. Make an `assets.toml`
   ```toml
   [variants.default]
   texture = "beach_bear_472"
   ```
4. Make a `bitmap.bits` file and define all of the "bit to movement" translations there. <br/>
   For more information, please look at the [guide for working with the format](https://github.com/FlooferLand/showbiz/wiki/Bitmap-format) as it's the main thing you need to know about when making an addon

This is what your resource pack hierarchy should look like for a bot whose ID is `billy_bob`:

<img width="333" height="277" alt="image" src="https://github.com/user-attachments/assets/d85c6236-8401-4c0b-bfaf-13e1f1cf9a33" />


> [!WARNING]
> Addon creation is still somewhat undocumented. <br/>
> Consider joining our [Discord server](https://discord.gg/K7r6uHT6Xd) for support!
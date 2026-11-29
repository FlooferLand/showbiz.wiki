## Intro

You should first ask yourself if your addon is worth making, check around if someone has already made an addon that has what you're trying to do so you won't waste any time!

In general you should try and avoid making low quality retextures of the base Showbiz bots, or you should at least use [the variant system](https://github.com/FlooferLand/showbiz/wiki/Bot-assets) to pack several retextures into one singular bot, as 20 separate bots that are all retextures of the same bot floods the entire bot selection screen and makes scrolling through addons hell.

<img width="50%" alt="java_1pxs0gkBV9" src="https://github.com/user-attachments/assets/f68880db-a8a8-4eae-9da5-0c26eeb69322" />

_(no hate to these addons, they were made before the variant system, but it's become a real problem!)_



## Software

Showbiz like most of Minecraft requires [Blockbench](https://www.blockbench.net) for modeling, as Minecraft can only accept models that are made out of cubes.

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/8d6bb37b-c52d-4a49-8512-8ee0c4061b30" />


This isn't a Blockbench tutorial, so if you're stuck on using Blockbench there are several resources on YouTube!


## Setup

Make sure to install the GeckoLib plugin and create your model using the GeckoLib Animated Model format.

<a href="https://wiki.geckolib.com/docs/geckolib5/Setup/Blockbench/blockbench_plugin/" target="_blank">
  <img height="96" alt="image" src="https://github.com/user-attachments/assets/b3ba6e5d-c418-4e20-aef7-aeb0d8f7654d" />
</a>

## Requirements

- Make or pose your model to be naturally sitting in the default pose of the animatronic _(when all bits are turned off)_ <br/>
  Showbiz can't use an animation as the default pose of your model due to constraints with Blockbench.
- Make a bone hierarchy that makes sense, and try to keep bones to a minimum. <br/>
  Don't use bones as folders, bones are joints, so only make a new bone if you need geometry to be under a joint that needs to move.
- Don't make animations here unless you absolutely have to, as bots are mainly animated by the mod's physics engine using the bits file format.
- Your model must have an ID, which is used in the later steps of addon development. For instance, Rolfe DeWolfe's ID is `rolfe_dewolfe`. <br/>
  That is the full name of the animatronic, lowercase, using `snake_case` formatting. This will be used later.

## I'm done modeling!

Now that your model is done, you need to [make an addon](https://github.com/FlooferLand/showbiz/wiki/Addon-setup) to add it in!

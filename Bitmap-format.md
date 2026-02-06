The Bitmap format _(.bits)_ is used to map bones to bit values.

For instance, bones tied to bit 166 will be moved when bit 166 is triggered.

I made this format as no other RR-compatible engine has a way to add brand new user-made characters,
and being able to tell the engine how you want every individual part of the bot to react when a bit value is sent out is important for features like physics.


> [!NOTE]
> Make sure to use VSCode and the [official VSCode extension](https://marketplace.visualstudio.com/items?itemName=FlooferLand.showbiz) while working with this format, as it is FAR easier


## Examples

An example bits file is available [here](https://github.com/FlooferLand/showbiz/blob/main/src/main/resources/assets/showbiz/showbiz/bots/billy_bob/bitmap.bits) _(or browse this mod's repository and look inside `src/main/resources/assets/showbiz/showbiz/*`)_


## Guide

Say we are working with this file:

<img height="320px" alt="image" src="https://github.com/user-attachments/assets/3429e178-cf8f-45f6-ab5d-6400a7e6a3ac" />


I'll be dissecting it so its easier for you to understand how it works!

1. We first set up the mappings to for example tell Showbiz we'll be using Billy Bob if players are trying to
   play a standard RR Engine tape, or Bonnie if they're trying to play a Faz-Anim tape.

   <img height="50" alt="image" src="https://github.com/user-attachments/assets/ed58f55a-a82f-4710-981e-0927355c5e32" />

   This is because Showbiz tries to maintain support for several RR Engine formats, as it is a bummer making a tape for one engine
   and not being able to play it on another, especially as many share common characters _(ex: both Beach Bear and Bonnie have a guitar, a body tilt movement, etc)_

2. Next is a block.
   
   <img height="96" alt="image" src="https://github.com/user-attachments/assets/882cfc58-4224-4c8f-b497-53aa8ed101f0" />

   Blocks are responsible for performing actions when a bit value is received.

   For instance, this reacts to the `body_lean` it receives from any mapping. In our case, that is either Billy Bob's or Bonnie's `body_lean`.

   - **`any/faz/rae`** **`<move>`** <br/>
      The very first word here _(`any`)_ refers to the mapping. `any` is a special keyword that refers to any/all possible mappings.

      The `<move>` can either be a name or an ID.
      
      Showbiz tries to abstract the actual bit ID numbers away to more easily allow sharing moves between different show formats, but you can still use them _(ex: `rae 166` to address Beach Bear's jaw)_

   - Block functions _(look at the section below)_

3. This block chains together several `rotate` functions. <br/>
   Functions are read from top to bottom, and will be executed at precisely the same time <br/>

4. By using a comma, you can target several bit values to make them trigger the same block. <br/>
   This just saves you time while writing, and makes things more readable.


## Available block functions
  
- `flow <speed>` <br/>
  This function sets the speed at which the movement should move by. Any range between `0.1` and `2.0` is accepted.
     
- `rotate <bone> <x> <y> <z>` <br/>
  This function rotates a bone on an axis
     
- `move <bone> <x> <y> <z>` <br/>
  This function moves a bone on an axis <br/>
  _Currently only integer values are supported_

- `anim <name>` <br/>
  Plays an animation if any are found inside the bot's `models/<bot_id>.animation.json` <br/>
  Note that there are some restrictions on the animation name that you need to set up inside Blockbench:
  - There must be two animations present, one postfixed with `on` that will be played and held when the bit first turns on, and the other postfixed with `off`
  - The animations all need to be prefixed with `animation.<bot_id>`
  
  For example, we have these in Blockbench: `animation.billy_bob.eyelids.on`, `animation.billy_bob.eyelids.off`
  They are referenced as such in the bits file: `anim "eyelids"`
  
  **Animations don't use the physics engine**, using `rotate` and `move` is recommended unless you need to perform a complex movement that's not possible through those functions. <br/>
  Animations will end up looking stiff unless you manually bake wiggle into your animations, as the physics engine cannot process wiggle for animated movement
  

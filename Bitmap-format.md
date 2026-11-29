The Bitmap format _(.bits)_ is used to map bones to bit values.

For instance, bones tied to bit 166 will be moved when bit 166 is triggered.

I made this format as no other RR-compatible engine has a way to add brand new user-made characters,
and being able to tell the engine how you want every individual part of the bot to react when a bit value is sent out is important for obvious reasons.


> [!NOTE]
> Make sure to use either the [VSCode extension](https://marketplace.visualstudio.com/items?itemName=FlooferLand.showbiz) or the [Intellij plugin](https://plugins.jetbrains.com/plugin/34710-showbiz) while working with this format as it is FAR easier
> 
> If you've never used either, we recommend [VSCode](https://code.visualstudio.com), and you can manually install the Showbiz extension via the extensions panel on the left


## Examples

An example bits file is available [here](https://github.com/FlooferLand/showbiz/blob/main/src/main/resources/assets/showbiz-wp5/showbiz/bots/beach_bear/bitmap.bits) _(or browse this mod's repository and look inside `src/main/resources/assets/showbiz/showbiz/*`)_


## Guide

Say we are working with this file:

<img width="390" height="410" alt="image" src="https://github.com/user-attachments/assets/b3754a73-92ea-4c8e-8eec-f33dd88f487a" />



I'll be dissecting it so its easier for you to understand how it works!

1. These two lines might seem a bit redundant, but they are very important.
   We first set up the mappings to tell Showbiz we'll be using Rock-afire's Beach Bear if players are trying to
   play a Rock-afire (RAE) show, or Wolf-Pack 5's Beach Bear if they're trying to play a Wolf-Pack 5 (WP5) show.

   <img width="164" height="50" alt="image" src="https://github.com/user-attachments/assets/d024bd11-4227-45c6-801a-8598a20503b2" />

   This is because Showbiz tries to maintain support for several RR Engine formats and characters, which allows you to for instance play a Rock-afire show on the Wolf-Pack 5 _(in this example, both RAE Beach Bear and WP5 have roughly the same movements and are mapped together)_

2. Next is a block.
   
   <img width="253" height="145" alt="image" src="https://github.com/user-attachments/assets/a574b749-aea3-4788-906c-fb41ef23653b" />


   Blocks are responsible for performing actions when a bit value is received.

   For instance, this reacts to Beach Bear's mouth/jaw bit for both RAE Beach and WP5 Beach.

   - **`any/rae/wp5/faz`** **`<bit>`** <br/>
      The very first word here _(`wp5`)_ refers to the Wolf-Pack 5 mapping, and `rae` here would refer to the Rock-afire mapping. <br/>
      These are indeed the same mapping reference names we set at the start of the file. <br/>
      This line filters for either the Wolf-Pack 5 "38" bit, _OR_ Rock-afire Explosion's "166" bit <br/>

      There is also `any` we could use, which is a special keyword that refers to any/all possible mappings, which you can use for custom bots that don't use any mappings Showbiz comes with.

      `flow` and `rotate` here are something called a command, and the inside of a block is sorta similar to Minecraft's command system if you're familiar, just without any slashes starting the lines.
      
      The first `flow` command tells it to set the `speed` to in `0.7` and out `1.0`. <br/>
      This works with the same values RR Engine's flows use for compatibility reasons, and shares the same `speed`/`accel`/`smash`/`smash_speed`.
      
      The first `rotate` makes the `Jaw` bone rotate -35 degrees on the `x` axis

## Block functions
For more information, look at the [Bitmap API reference page](https://github.com/FlooferLand/showbiz/wiki/Bitmap-API-reference),
as it lists all of the commands you can call

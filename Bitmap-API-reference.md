> [!NOTE]
> "Syntax" is a programming term for the way text is formatted.


## How to read these

Normal text is generally a command name.

Things encased in `<>` or `[]` are parameters. <br/>
`<>` is used for named parameters, while, `[]` is used for target parameters. <br/>
Target parameters don't need to be prefixed with their name and they're always the first parameter.

`|` is used to separate possible values for parameters. <br/>
For example, you have `yes|no`, which means either `yes` or `no`


## Types
- `number`: A number, can either be an int or a float
- `boolean`: Either `yes` or `no`
- `string`: A piece of text placed in quotations _(ex: `"Hello World!"`)_


## Available block commands
  
- `flow <speed|accel|smash|smash_speed> <in:number> <out:number>` <br/>
  This function sets the speed at which the movement should move by. <br/>
  Any range between `0.1` and `2.0` is accepted.
     
- `rotate [bone:string] <x:number> <y:number> <z:number>` <br/>
  This function rotates a bone via the physics engine
     
- `move [bone:string] <x:number> <y:number> <z:number>` <br/>
  This function moves a bone via the physics engine <br/>
     
- `scale [bone:string] <x:number> <y:number> <z:number>` <br/>
  This function scales a bone via the physics engine <br/>

- `anim [name:string]` <br/>
  Plays a short movement animation if any are found inside the bot's `models/<bot_id>.animation.json` <br/>
  Note that there are some restrictions on the animation name that you need to set up inside Blockbench:
  - There must be two animations present, one postfixed with `on` that will be played and held when the bit first turns on, and the other postfixed with `off`
  - The animations all need to be prefixed with `animation.<bot_id>`
  
  For example, we have these in Blockbench: `animation.billy_bob.eyelids.on`, `animation.billy_bob.eyelids.off`
  They are referenced as such in the bits file: `anim "eyelids"`
  
  **Animations don't use the physics engine**, using `rotate` and `move` is recommended unless you need to perform a complex movement that's not possible through those functions. <br/>
  Animations will end up looking stiff unless you manually bake wiggle into your animations, as the physics engine cannot process wiggle for animated movement

- `type <pneumatic|effect|servo>` `(default: pneumatic)` <br/>
  Specify the type of movement. <br/>
  Currently supported types:
  - `pneumatic`: Default for now
  - `effect`: Disables sounds for the movement

- `held [boolean]` `(default: no)` <br/>
  Specify whenever the bones should reset or not when their bit is released. <br/>
  Useful for cyberamic body turns or faking analog movements using bits in general

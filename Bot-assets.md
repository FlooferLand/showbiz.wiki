The `assets.toml` file inside bots is used for specifying where textures and models are located on the client. <br/>
This is generally optional unless you want to create multiple variants of the same bot.

Without an `assets.toml` the mod generally uses your bot's ID to guess where the assets are.

<img width="335" height="252" alt="image" src="https://github.com/user-attachments/assets/2b374a10-a0c4-43a6-98da-d82208b93f20" />

`default` is a reserved variant in this case, which is chosen by default.
`armless` is a normal variant name, you can name it anything as long as it's using `snake_case`.

You can define as many variants as you need

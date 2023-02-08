# 🎉 Welcome to the Confetti wiki!

Confetti is a powerful minecraft data-pack framework, allowing for a blazingly fast development and effortless fabulous player experience!

# How it works

## Loading process
When the data-packs are loaded (starting the server, using `/reload` command) Confetti will delay the internal loading process until there's a player online, to ensure several important things:
* Messages aren't being broadcast to the void, there's a player who can read them;
* Certain commands require a player online (such as detecting Minecraft version using `DataVersion` NBT Tag).

After the condition is met, Confetti will load and process all the registered data-packs.
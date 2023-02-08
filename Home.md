# 🎉 Welcome to the Confetti wiki!

Confetti is a powerful minecraft data-pack framework, allowing for a blazingly fast development and effortless fabulous player experience!

* [**How it works**](#how-it-works)
* [**Dependencies**](#dependencies)

***

# How it works

* [Loading process](#loading-process)
* [Threads](#threads)

## Loading process
When the data-packs are loaded (starting the server, using `/reload` command) Confetti will delay the internal loading process until there's a player online, to ensure several important things:
* Messages aren't being broadcast to the void, there's a player who can read them;
* Certain commands require a player online (such as detecting Minecraft version using `DataVersion` NBT Tag).

After the condition is met, Confetti will load and process all the registered data-packs.

## Threads
Confetti has several threads (scheduled functions that are constantly re-scheduling themselves):
| Name | Description | Frequency |
| ---- | ----------- | --------- |
| Tick | The tick process that is run after the data-packs are loaded | 1 tick |
| Player | The tick executed as & at every player in the world | 1 tick |
| Garbage collector | Removes unused data from data storage and scoreboards | 30 seconds |

***

# Dependencies
Confetti provides a dependency checking for Minecraft & other data-packs. This means:
* Players will be notified when using an unsupported minecraft version;
* Developers can require things like Libraries, Cores, etc.
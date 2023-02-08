# Registering your first data-pack
> You can generate the data entry using [**Confetti Generator**](https://confettimc.github.io/loader) to simplify the process.

...

# The basics

> Use entity with tag `confetti.container` to get the lowest point (-64 or 0 based on the version). **For example**:
```mcfunction
execute at @e[type=marker, tag=confetti.container] run loot insert ~ ~ ~ loot minecraft:chests/ancient_city
```

* API Uses `confetti API` storage;
* API Uses `api` scoreboard;
    * Fake players starting with "^" is an input to a call;
    * Fake players starting with "#" are local variables that should not be used;
    * Everything else is the output of API;
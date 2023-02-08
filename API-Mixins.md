Mixins allow for introducing custom implementation inside of certain functions. All types of mixins use function tags under the `confetti:mixins/*` path.

Before running a certain function you must set custom `<Scoreboard>` to a corresponding `<Id>` inside of modifier function. For example:
```mcfunction
scoreboard players set #Modifier my_scoreboard 6
function api:confetti/something/that/uses/modifier
```

* [**Modifiers**](#modifiers)

***

# Modifiers
Modifiers are used to modify database entries:

### Players `#confetti:mixins/database/players/modifiers`
Containing functions must follow the following format:
```mcfunction
# Modify the API.Player entry
execute if score <Scoreboard> matches <Id> run data modify storage confetti API.Player.???
```
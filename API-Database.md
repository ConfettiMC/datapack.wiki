Database stores persistent data as a storage (`confetti Database.*`) or/and as a scoreboard (`confetti_db`).

* [**Players**](#players)

***

# Players

Every player gets a unique ID and an entry in the database storage. You can access the id inside `<Player> confetti_db` scoreboard, but you **must not** modify the value of it under any circumstances!

Fetching and modifying database entries is done using the following API entry points:
| Entry point | Description | Input | Output |
| ----------- | ----------- | ----- | ------ |
| `api:confetti/database/players/fetch/by_id` | Returns the entry using player's ID | `^Id api` | `confetti API.Player` |
| `api:confetti/database/players/fetch/by_executor` | Returns the entry using executor's UUID | *None* | `confetti API.Player` |
| `api:confetti/database/players/modify/by_id` | Modifies the entry using [Modifier Mixin](https://github.com/ConfettiMC/datapack/wiki/API-Mixins#modifiers) using player's ID | `^Id api` | *None* |
| `api:confetti/database/players/modify/by_executor` | Modifies the entry using [Modifier Mixin](https://github.com/ConfettiMC/datapack/wiki/API-Mixins#modifiers) using executor's UUID | *None* | *None* |
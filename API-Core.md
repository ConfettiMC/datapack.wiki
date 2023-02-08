Core is a part most of the time related to Minecraft core features.

* [Fetch minecraft version](#fetch-minecraft-version)
* [Fetch player name](#fetch-player-name)

***

# Fetch minecraft version
Returns minecraft version in a human readable format, for example: `1, 16, 4`.
> * **Inputs:** *None*
> * **Endpoints:**
>     * `api:confetti/core/fetch_minecraft_version/as_data`
>         * **Output**: `confetti API.MinecraftVersion`
>     * `api:confetti/core/fetch_minecraft_version/as_score`
>         * **Output**:
>             * `MC.Primary api` - **X**.+.+ (1st digit of version)
>             * `MC.Major api` - +.**X**.+ (2nd digit of version)
>             * `MC.Minor api` - +.+.**X** (3rd digit of version)
>             * `MC.Weight api` - Weighted version for comparison calculated as `(Primary × 1,000,000) + (Major × 1,000) + Minor`
>             * `MC.DataVersion api` - the input DataVersion echo'd back

***

# Fetch player name
Returns the player name as a regular string, for example: `"BubbleFish"`.
> * **Inputs:** *None*
> * **Executor:** Must be ran as a player whose name you wish to fetch
> * **Endpoints:**
>     * `api:confetti/core/fetch_player_name`
>         * **Output**: `confetti API.PlayerName`
There are two endpoints that you can use to get data regarding the current leaderboards: `/daily` and `/weekly`.

## Getting current daily statistics.

Sending a GET request to `https://thronebutt.com/daily/?json` will return a JavaScript object with following properties:

* `date` - Current date in YYYY-MM-DD format.
* `page` - The page that you requested (`1` if you did not request any.)
* `total_pages` - The amount of pages total. Going over this number will result in the `scores` array being empty.
* `scores` - An array of JavaScript objects with following properties: 
    - `uuid` - Score unique identifier (currently not used).
    - `userid` - Thronebutt user ID.
    - `score` - Player's score.
    - `character` - The ID of the character that the player used. A list of values is available [here](https://steamcommunity.com/sharedfiles/filedetails/?id=537415242#822324).
    - `last_hit` - The ID of the enemy that the player was last damaged by. A list of values is available [here](http://nuclear-throne.wikia.com/wiki/Stream_Keys#Lasthit) (click "Expand").
    - `loops`, `world`, `level` - The location in which the player died.
    - `crown` - The ID of the crown that the player used.
    - `wep_1`, `wep_2` - The weapons that the player used.
    - `b_skin` - `true` if the player used the B skin, `false` otherwise.
    - `ultra` - Which Ultra Mutation the player picked (a number between 1 and 3).
    - `character_level` - The level of the character on death/victory.
    - `leaderboard_id` - Internal leaderboard ID.
    - `created_at`, `updated_at` - Time and date on which the score was first seen and last updated. The difference between those two will usually be the duration of the run.
    - `steamid`, `name`, `avatar_url` - Steam details of the player.
    - `twitch` - Twitch account of the player, if any.
    - `rank` - The player's rank on the current leaderboards.
* `leaderboard` - A JavaScript object consisting of leaderboard data.
* `averages` - A JavaScript object consisting of the following properties:
    - `count` - The amount of players in total on the current leaderboards.
    - `avg` - The average score on the current leaderboards.

You can fetch the following pages by issuing a GET request to `https://thronebutt.com/daily/{page}/?json`.

## Getting current weekly statistics

The `/weekly` endpoint functions in the same way as the `/daily` one, with some minor differences:

* `date` will show a YYYY-WW format
* `type` in `leaderboard` will always be `1`.
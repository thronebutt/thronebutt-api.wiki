The `/player/{id}` endpoint lets you access detailed data on a particular player. You may use either the Thronebutt user ID or the Steam 64-bit unique identifier as the ID (`https://thronebutt.com/player/76561198054979849/?json` and `http://thronebutt.com/player/2/?json` will lead you to the same profile).

The `player` endpoint returns a JavaScript object with following properties:

* `player` - A JavaScript object with player's name, Thronebutt ID, Steam ID and Steam avatar URL.
* `scores` - An array of JavaScript objects detailing the player's latest 30 scores with properties as explained in the [Getting Daily Statistics](https://github.com/thronebutt/thronebutt-api/wiki/Getting-daily-and-weekly-statistics#getting-current-daily-statistics) articles with some differences:
    - Leaderboard details are added to the score details
    - There's an additional `runs` property which details how many runs were on that particular leaderboard.
* `records` - A JavaScript object with the following properties:
    - `max_score` - Player's personal best score.
    - `total_score` - Sum of player's scores.
    - `most_used_character`, `most_used_character_count` - ID of the player's most used character and the amount of times they played with them.
    - `characters` - A JavaScript object which details how many times a player played with a certain character.
    - `weapons` - A JavaScript object detailing the player's top 10 most used weapons.
    - `most_used_weapon`, `most_used_weapon_count` - ID of the player's most used weapon and the amount of times they played with it.
    - `cumulative_score` - An array of JavaScript objects detailing the player's cumulative score change over the previous 30 days.
* `highscores` - An array of JavaScript objects detailing the player's 5 best (score-wise) runs. 
* `wins` - The amount of times the player won a daily.
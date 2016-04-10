You can search for players by their Steam name using the `/search` endpoint. It will accept a `q` parameter - a HTML encoded name of the player you are looking for, and as with any other request, you'll also have to define `json`. 

The result will be an array of Javascript objects with the following parameters:

* `name` - Player's Steam name
* `id` - Player's Thronebutt ID
* `steamid` - Player's Steam ID
* `avatar_url` - Player's Steam avatar URL.

Example request: `http://thronebutt.local/search/?q=Kiss-Shot&json`

Example result: 

    [
            {
                "name": "Kiss-Shot",
                "id": 2,
                "steamid": 76561198054979849,
                "avatar_url":"https:\/\/steamcdn-a.akamaihd.net\/steamcommunity\/public\/images\/avatars\/e9\/e9e7db222281b3fbd97836331cdef0fde2f4222c.jpg"
            }
    ]

Note that unlike the regular version of the search, the API will not automatically redirect you to a profile if it's the only result found.

Also note that Steam profiles on Thronebutt are updated on a set schedule to optimize Steam API usage, and that it might be some time before names and avatars are updated, especially for less active players. This method is provided for convenience, but you are most likely better off using Steam's API.
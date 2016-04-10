Welcome to the Thronebutt API wiki.

This wiki details the usage of the [Thronebutt](https://thronebutt.com) public API. The code in the repository is an example use case of the API - a small [Discord](http://discordapp.com) bot coded in [Ruby](http://ruby-lang.org). 

# How to use

Add a `?json` parameter to the resource you want to fetch and it will be returned to you in JSON format. Currently supported endpoints are:

* `/daily/{page}` - Gets the current daily statistics. If page is not specified, gets the first page.
* `/weekly/{page}` - Gets the current weekly statistics. If page is not specified, gets the first page.
* `/player/{userid|steamid}` - Gets a player's profile. The profile ID can either be the Thronebutt ID or the Steam 64-bit identifier.
* `/search?q={query}` - Searches for a player by name and returns their avatars, Thronebutt IDs and Steam 64bit IDs.

More endpoints will be available soon.

## Rate limits

You may make 60 requests per minute to all endpoints. You can monitor your usage by looking at `X-RateLimit-Limit` and `X-RateLimit-Remaining` headers in the HTTP response. Going over the limit will cause your IP to be banned from accessing the website for a short period of time. 


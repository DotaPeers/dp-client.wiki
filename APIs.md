# [OpenDotaAPI](https://docs.opendota.com/)

- no API key needed
- 1 call per second
- 50.000 calls per month
- uses 32 bit account ID

## [General information about a player](https://docs.opendota.com/#tag/players%2Fpaths%2F~1players~1%7Baccount_id%7D%2Fget)

- Currently in use, to be replaced by Steam Web API

[/players/{account_id}](/players/{account_id})

## [Peers of a player](https://docs.opendota.com/#tag/players%2Fpaths%2F~1players~1%7Baccount_id%7D~1peers%2Fget)

[/players/{account_id}/peers](/players/{account_id}/peers)

## [Pros played with](https://docs.opendota.com/#tag/players%2Fpaths%2F~1players~1%7Baccount_id%7D~1pros%2Fget)

[/players/{account_id}/pros](/players/{account_id}/pros)



# [Steam Web API](https://steamcommunity.com/dev)
- API key needed
- API key needs to be kept hidden
- 1 call per second
- 100.000 calls per day
- uses 64 bit account ID

## General information about a player

- To replace the OpenDotaAPI information about a certain player.

### GetPlayerSummaries (v0002)

Example URL: http://api.steampowered.com/ISteamUser/GetPlayerSummaries/v0002/?key=XXXXXXXXXXXXXXXXXXXXXXX&steamids=76561197960435530 (This will show Robin Walker's profile information.)

Returns basic profile information for a list of 64-bit Steam IDs.

##### Arguments

- steamids
  -  Comma-delimited list of 64 bit Steam IDs to return profile information for.  Up to 100 Steam IDs can be requested.
- format
  -  Output format. *json* (default), *xml* or *vdf*.1

##### Return Value

Some data associated with a Steam account may be hidden if the user  has their profile visibility set to "Friends Only" or "Private".  In  that case, only public data will be returned.

## Friend List

### GetFriendList (v0001)

Returns the friend list of any Steam user, provided their Steam Community profile visibility is set to "Public".

Example URL: http://api.steampowered.com/ISteamUser/GetFriendList/v0001/?key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX&steamid=76561197960435530&relationship=friend

##### Arguments

- steamid
  -  64 bit Steam ID to return friend list for.
- relationship
  -  Relationship filter. Possibles values: *all*, *friend*.
- format
  -  Output format. *json* (default), *xml* or *vdf*.

##### Result data

The user's friends list, as an array of friends. Nothing will be returned if the profile is private.

## Owned Games

- use not planned, but interesting nonetheless

### GetOwnedGames (v0001)

GetOwnedGames  returns a list of games a player owns along with some  playtime information, if the profile is publicly visible.  Private,  friends-only, and other privacy settings are not supported unless you  are asking for your own personal details (ie the WebAPI key you are  using is linked to the steamid you are requesting).

Example URL: http://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=XXXXXXXXXXXXXXXXX&steamid=76561197960434622&format=json

##### Arguments

- steamid
  -  The SteamID of the account.
- include_appinfo
  -  Include game name and logo information in the output.  The default is to return appids only.
- include_played_free_games
  -  By default, free games like Team Fortress 2 are excluded (as  technically everyone owns them).  If include_played_free_games is set,  they will be returned if the player has played them at some point.  This is the same behavior as the games list on the Steam Community.
- format
  -  Output format. *json* (default), *xml* or *vdf*.
- appids_filter
  -  You can optionally filter the list to a set of appids.  Note  that these cannot be passed as a URL parameter, instead you must use the JSON format described in [Steam_Web_API#Calling_Service_interfaces](https://developer.valvesoftware.com/wiki/Steam_Web_API#Calling_Service_interfaces).  The expected input is an array of integers (in JSON: "appids_filter: [ 440, 500, 550 ]" )
# Documentation for using the Steamworks API for the widget

The widget will take a steam vanity name and use that to retrieve a list of owned games. 

1. [Generate an Access Token](https://steamcommunity.com/login/home/?goto=%2Fdev%2Fapikey)
1. Find the 64bit steam id for a user
    1. Use [this](https://steamid.io/lookup/) to lookup the 64bit id for a user (found through [this tutorial](https://danbeyer.github.io/steamapi/page1.html))
    1. `GET https://api.steampowered.com/ISteamUser/ResolveVanityURL/v1/?key=<Access Token from step 1>&vanityurl=<steam name>`
1. Make the request to the owned games endpoint with:
    - ```
         GET https://api.steampowered.com/IPlayerService/GetOwnedGames/v1/
         ?key=<Access Token from step 1>
         &steamid=<steam id from step 2>
         &include_appinfo=true
      ```
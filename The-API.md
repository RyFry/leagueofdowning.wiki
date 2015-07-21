##Background for API
REST is an architectual style that uses HTTP calls for communication between the client and server. OUr API is currently up and running. The link to the API can be found [here](http://docs.leagueofdowningapi.apiary.io/#) and we have our `.apib` file in the repo.

##The API
The API itself handles requests for each of our three models: champions, items, and players. Each request to receive information about each model will return information about one of the web pages we currently have. We have methods for retrieving a json of all the champions, and methods for retrieving a json containing information on a single champion. This works for the other models as well. In order to access the API you need to go to `http://leagueofdowning.link/api/` and append what you would like after the url.

##Champions
###Single Champion
To retrieve a json on a champion you send a request for a single champion. The url for example in this case would be `http://leagueofdowning.link/api/champions/1` where `1` is the champion ID for the champion you want the json of. You can access the list of champion ids by going to `leagueofdowning.link/champions/` and you will see a list of all the champions including their ID for use with the API. This request will get you a json containing the following information for a champion: `champion_id`, `name`, `role`, `title`, `lore`, `image`, `passive_name`, `passive_image`, `passive_description`, `q_name`, `q_image`, `q_description`, `w_name`, `w_image`, `w_description`, `e_name`, `e_image`, `e_description`, `r_name`, `r_image`, `r_description`, and `recommended_items`. The `image` fields are urls to the images. We had to change in our code part of the URL since the API we data scraped that urls from has updated their version number. In the urls you will see `5.13.1` and that needs to be a `5.2.1`. This can be easily fixed by doing a string replacement on the urls to fix the urls' version number for the image. The `recommended_items` field returns a list of the items recommended for the champion.


###List/Group Champions
To retrieve a json of information on all champions you send a request for the list. The url for this would be `http://leagueofdowning.link/api/champions/` This request will get you a json containing the following information for every champion in our database: `champion_id`, `name`, `role`, `title`, `lore`, `image`, `passive_name`, `passive_image`, `passive_description`, `q_name`, `q_image`, `q_description`, `w_name`, `w_image`, `w_description`, `e_name`, `e_image`, `e_description`, `r_name`, `r_image`, `r_description`, and `recommended_items`.


##Players
###Single Player
To retrieve a json on a player you send a request for a single player. The url for example in this case would be `http://leagueofdowning.link/api/players/2178` where `2178` is the player ID for the player you want the json of. You can access the list of player ids by going to `leagueofdowning.link/players/` and you will see a list of all the players including their ID for use with the API. This request will get you a json containing the following information for a player: `player_id`, `first_name`, `last_name`, `team_name`, `ign`, `bio`, `image`, `role`, `kda`, `gpm`, `total_gold`, and `games_played`. The `image` field is a url to the image. We had to change in our code part of the URL since the API we data scraped that url from has updated their version number. In the url you will see `5.13.1` and that needs to be a `5.2.1`. This can be easily fixed by doing a string replacement on the url to fix the url's version number for the image.

###List/Group Players
To retrieve a json of information on all players you send a request for the list. The url for this would be `http://leagueofdowning.link/api/players/` This request will get you a json containing the following information for every player in our database: `player_id`, `first_name`, `last_name`, `team_name`, `ign`, `bio`, `image`, `role`, `kda`, `gpm`, `total_gold`, and `games_played`.

##Items
###Single Item
To retrieve a json on an item you send a request for a single item. The url for example in this case would be `http://leagueofdowning.link/api/items/3266` where `3266` is the item ID for the item you want the json of. You can access the list of item ids by going to `leagueofdowning.link/items/` and you will see a list of all the items including their ID for use with the API. This request will get you a json containing the following information for a item: `item_id`, `name`, `description`, `base_gold`, `sell_gold`, `total_gold`, `image`. The `image` field is a url to the image. We had to change in our code part of the URL since the API we data scraped that url from has updated their version number. In the url you will see `5.13.1` and that needs to be a `5.2.1`. This can be easily fixed by doing a string replacement on the url to fix the url's version number for the image.

###List/Group Items
To retrieve a json of information on all items you send a request for the list. The url for this would be `http://leagueofdowning.link/api/items/` This request will get you a json containing the following information for every item in our database: `item_id`, `name`, `description`, `base_gold`, `sell_gold`, `total_gold`, `image`.

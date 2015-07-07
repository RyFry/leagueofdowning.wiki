##Background for API
REST is an architectual style that uses HTTP calls for communication between the client and server. Our API at this point does not actually work, since we do not have a database, but it is created and ready to use for our next phase when we have our database set up. The link to the API can be found [here](http://docs.leagueofdowningapi.apiary.io/#) and we have our `.apib` file in the repo.

##The API
The API itself handles requests for each of our three models: champions, items, and players. Each request to receive information about each model will return information about one the web pages we currently have. We have methods for retrieving information for a group of champions, or a single champion. This works for the other models as well.

##Champions
###Single Champion
To retrieve information on a champion you send a request for a single champion. The information you receive will be `champion_name`, `champion_role`, `champion_lane`, `champion_counters`, `champion_items`, `picture`, `abilities` (which has a dictionary of information on abilities for `q`, `w`, `e`, and `r`), `picture_q`, `picture_w`, `picture_e`, `picture_r`, and `response_uri`.

###List/Group Champions
To retreive a list or group of champions, you specify the start and end of the query and then you will receive a list of champions, each containing the fields of a champion which are: `champion_name`, `champion_role`, `champion_lane`, `champion_counters`, `champion_items`, `picture`, `abilities` (which has a dictionary of information on abilities for `q`, `w`, `e`, and `r`), `picture_q`, `picture_w`, `picture_e`, `picture_r`, and `response_uri`.


##Players
###Single Player
To retrieve information on a player you send a request for a single player. The information you receive will be `name`, `age`, `position`, `total_wins`, `session_wins`, `team`, `avg_kda`, `avg_gold_per_min`, `avg_total_gold`, and `most_played_champions`.

###List/Group Players
To retreive a list or group of players, you specify the start and end of the query and then you will receive a list of players, each containing the fields of a single player which are: `name`, `age`, `position`, `total_wins`, `session_wins`, `team`, `avg_kda`, `avg_gold_per_min`, `avg_total_gold`, and `most_played_champions`.

##Items
###Single Item
To retrieve information on an item you send a request for a single item. The information you receive will be `item_name`, `stats`, `description`, `cost`, `recipe`, and `item_picture`.

###List/Group Items
To retreive a list or group of items, you specify the start and end of the query and then you will receive a list of items, each containing the fields of an item which are: `item_name`, `stats`, `description`, `cost`, `recipe`, and `item_picture`.

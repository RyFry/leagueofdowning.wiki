##Background for API
REST is an architectual style that uses HTTP calls for communication between the client and server. Our API at this point doesn't actually work, since we do not have a database, but it is created and ready to use for our next phase when we have our database set up. The link to the API can be found [here](http://docs.leagueofdowningapi.apiary.io/#) and we have our apib file in the repo.

##The Apiary
The apiary itself handles requests for each of our three models: champions, items, and players. Each request to receive information about each will return the information that each of our html pages currently have. We have methods for retreiving information for a group of champions, or a single champion. This works for the other models as well.

##Champions
###Single Champion
To retrieve a champion you will send a request for a single champion. The information you receive will be `champion_name`, `champion_role`, `champion_lane`, `champion_counters`, `champion_items`, `picture`, `abilities` (which has a dictionary of information on abilities for `q`, `w`, `e`, `r`), `picture_q`, `picture_w`, `picture_e`, `picture_r`, and `response_uri`.

###List/Group Champions
To retreive a list or group of champions, you specify the start and end of the query and then you will receive a list of champions, each containing the fields of a champion which are: `champion_name`, `champion_role`, `champion_lane`, `champion_counters`, `champion_items`, `picture`, `abilities` (which has a dictionary of information on abilities for `q`, `w`, `e`, `r`), `picture_q`, `picture_w`, `picture_e`, `picture_r`, and `response_uri`.


##Players
###Single Player
To retrieve a players you will send a request for a single champion. The information you receive will be `name`, `age`, `position`, `total wins`, `session wins`, `team`, `avg kda`, `avg gold per min`, `avg total gold`, and `most played champions`.

###List/Group Players
To retreive a list or group of players, you specify the start and end of the query and then you will receive a list of players, each containing the fields of a champion which are: `name`, `age`, `position`, `total wins`, `session wins`, `team`, `avg kda`, `avg gold per min`, `avg total gold`, and `most played champions`.

##Items
###Single Item
To retrieve a players you will send a request for a single item. The information you receive will be `item_name`, `stats`, `Description`, `cost`, `recipe`, and `item_picture`.

###List/Group Items
To retreive a list or group of items, you specify the start and end of the query and then you will receive a list of items, each containing the fields of a champion which are: `item_name`, `stats`, `Description`, `cost`, `recipe`, and `item_picture`.


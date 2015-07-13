![](http://yuml.me/7fd58229)

## Champions

Champions are the player-controlled characters in League of Legends. Players use their champions to interact with other players as well as their environment. There are many different champions that a player can choose to be and the pool of champions only gets bigger as time passes. Currently, there are 126 champions to choose from and each are very unique in what they have to offer. Champions can be categorized with other champions in several ways, such as what roles they can fulfill, but no two champions are even close to identical since each champion has a set of abilities that no other champion has.

Champions can be linked to players that have played that champion in their professional careers. Players can also show the champions that they have played and can link to each of those champions. Champions also  link to items because they have typical sets of items that they are associated with. Champions can be accessed through items too since some items are more tailored to certain champions.

## Items

Items are enhancements that a player may purchase for their champion to get stronger as the game progresses. They are bought with gold, the in-game currency, which can be granted in many different ways. There are currently 188 items but items are constantly getting changed, added, and removed so this number changes frequently. Each item is unique and gives different enhancements to the champion, which is why there are so many different possible builds a player can use. 

Items can be linked to champions because certain items are more suited for certain champions. Items can also be accessed through champions because some champions may use a certain item. 

## Players

League of Legends is associated with Esports and has its own competitive scene. Players form teams that win their way to the League Championship Series (LCS). Players that compete in the LCS are tracked just like in the more common sports associations. The information being tracked from each player consists of all sorts of in-game data, such as most played champions, average in-game statistics, and game records.

Players can link to the champions that they play in the competitive scene. Players can also be linked from champions that have been played by certain professionals.

## Models.py
The models.py file we have is what would be listening on our server for requests and would be returning information based on what is requested. The models file currently has returns for each of the champions, items, and players.

A champion will currently consist of: champion_name, champion_role, champion_lane, champion_counters, champion_items, champion_abilities. 
A player will currently consist of: player_name, player_age, player_position, total_wins, season_wins, season_losses, team_name, average_kda, average_gold_match, average_gold_total, pref_champions.
An item will currently consist of: item_name, item_stats, item_cost, item_stats, item_recipe.
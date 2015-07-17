![](http://yuml.me/bcf0bd1f)

## Champions

Champions are the player-controlled characters in League of Legends. Players use their champions to interact with other players as well as their environment. There are many different champions that a player can choose to be and the pool of champions only gets bigger as more and more get introduced to the game every few weeks or so. Currently, there are 126 champions to choose from and each are very unique in what they have to offer. Champions can be categorized with other champions in several ways, such as what roles they can fulfill, but no two champions are even close to identical since each champion has a set of abilities that no other champion has.

Champions can be linked to players that have played that champion in their professional careers. Players can also show the champions that they have played and can link to each of those champions. Champions also  link to items because they have typical sets of items that they are associated with. Champions can be accessed through items too since some items are more tailored to certain champions.

## Items

Items are enhancements that a player may purchase for their champion to get stronger as the game progresses. They are bought with gold, the in-game currency, which can be granted in many different ways. There are currently 267 items but items are constantly getting changed, added, and removed through game patches so this number is subject to change frequently. Each item is unique and gives different enhancements to the champion, which is why there are so many different possible builds a player can use. 

Items can be linked to champions because certain items are more suited for certain champions. Items can also be accessed through champions because some champions may use a certain item. 

## Players

League of Legends is associated with Esports and has its own competitive scene. Players form teams that win their way to the League Championship Series (LCS). Players that compete in the LCS are tracked just like in the more common sports associations. The information being tracked from each player consists of all sorts of in-game data, such as most played champions, average in-game statistics, and game records.

Players can link to the champions that they play in the competitive scene. Players can also be linked from champions that have been played by certain professionals.

## Models.py

The models.py file we have is what would be listening on our server for requests and would be returning information based on what is requested. The models file currently has returns for each of the champions, items, and players.

A champion will currently consist of: champion_id, champion_name, champion_role, champion_title, champion_lore, champion_image, champion_passive_name, champion_passive_image, champion_passive_description, champion_q_name, champion_q_image, champion_q_description, champion_w_name, champion_w_image, champion_w_description, champion_e_name, champion_e_image, champion_e_description, champion_r_name, champion_r_image, champion_r_description, and champion_recommended_items.

A player will currently consist of: player_id, player_first_name, player_last_name, player_team_name, player_ign, player_bio, player_image, player_role, player_kda, player_gpm, player_total_gold, player_games_played, and most_played_champions.

An item will currently consist of: item_id, item_name, item_description, item_base_gold, item_sell_gold, item_total_gold, item_image, from_items, and into_items.
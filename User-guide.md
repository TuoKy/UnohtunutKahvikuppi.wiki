# Downloads
* [Windows](https://www.dropbox.com/s/10w7pvbfqgpoot3/KnockoutArena%20Windows.zip?dl=0)
* [Mac](https://www.dropbox.com/s/4nwh0mcl53hbtf9/KnockoutArena%20Mac.zip?dl=0)  

Mirror:
* [Windows](https://drive.google.com/file/d/0BxyHsIYdLnYyODZFZ0FaWVhsWVk/view?usp=sharing)
* [Mac](https://drive.google.com/file/d/0BxyHsIYdLnYyMHNrNFhtN1dzV0k/view?usp=sharing)

# Starting the game
Simply click executable file. It is recommended to play this with a friend, for that is how it was intended to play, but you can also test the game out with 2 clients. Currently game doesn't support singleplayer mode.
![lobby1](https://i.imgur.com/BAPGLNV.png)
In the main menu you can select to set up lobby on Unity cloud servers via name and "Create" button. Currently only 20 simultaneous connections can be used. "List servers" button is used to search said servers.

![lobby2](https://i.imgur.com/5uOvZ5w.png)
These buttons are to create local lobbies. Those can be connected from same computer or via LAN. Dedicated server feature is not tested and not recommended.

To test the game, we suggest you to start 2 clients and local host a game with "Play and Host" button. Another client can connect to it with "Join" button.

Or if you happen to have second player for testing, just create a room with Matchmaker "Create" button. Then second player searches for all online games and the room should be found.

## Lobby
In lobby player can change their name and color which are used in game to recognize other players. When all players are connected click "Ready" button. During testing this required one player to be ready. Build version should require 2 or more players to be ready.

## In Game
Players spawn in prearranged positions and when they spawn again they are given one of the random spawn positions. Goal of the game is to knock other players from platforms to ocean. Hitting other players causes their percentage to increase. More percentage you have, further you will get knocked back. Player can hit other players with controls described below:
### Controls
* WASD : movement
* Space : Jump, can double jump
* Right mousebutton : Block. Currently does nothing but sets animation
* Left mousebutton : Short jab. Repeatedly clicking activates three move combo which uses kick as well
* Q : Stomp attack. jump above other player and while 
* E : Right long punch. Most useful attack currently
* 1 : Side Hook.
* F : Ranged attack nicknamed "Hadouken"

## Known problems and bugs
1. Hit seems to come too slow to player taking hit. Player hit seems to just teleport. Other player sees hit being made just fine.
1. Bottom corner percentages are written on client side. Sometimes they are different to those other players see above their head, which is set on server side. server side numbers are right. So client sometimes see lower knockout percentages on himself than he really has.
1. Attacks are mostly useless. E and F are mostly used. 3D fighting is hard to adjust right.
1. With 4 players Unity servers sometimes crash. This seems to be common problem.

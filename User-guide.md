# Starting game
![lobby1](https://i.imgur.com/BAPGLNV.png)
Simply click executable file. In main menu you can select to set up lobby on servers provided by Unity. Currently only 20 simultaneous connections can be used. Other button is to search said servers.

![lobby2](https://i.imgur.com/5uOvZ5w.png)
Below those buttons are buttons to create local lobbies. Those can be connected from same computer or via LAN. Dedicated server feature is not tested.

## Lobby
In lobby player can change their name and color which are used in game to recognize other players. When all players are connected click "Ready" button. During testing this required one player to be ready. Build version should require 2 players to be ready.

## In Game
Players spawn in prearranged positions and when they spawn again they are given one of the random spawn positions. Goal of the game is to knock other players from platforms to ocean. Player can hit other players with controls described below:
### Controls
* wasd : movement
* Space : Jump, can double jump
* Right mousebutton : Block. Currently does nothing but sets animation
* Left mousebutton : Short jab. Repeatedly clicking activates combo which uses kick as well
* Q : Stomp attack. jump above other player and while 
* E : Right long punch. Most useful attack currently
* 1 : Side Hook.
* F : Ranged attack nicknamed Hadouken 

## Known problems and bugs
1. Hit seems to come too slow to player taking hit. Player hit seems to just teleport. Other player sees hit being made just fine.
1. Bottom corner percentages are written on client side. Sometimes they are different to those other players see above their head, which is set on server side. server side numbers are right. So client sometimes see lower knockout percentages on himself than he really has.
1. Attacks are mostly useless. E and F are mostly used. 3D fighting is hard to adjust right.
1. With 4 players Unity servers sometimes crash. This seems to be common problem.

# Disclaimer
This page deals with the current multiplayer support, which is currently under development.
This feature will be released with Beta Release 3.
A game server will not make it into the game till Beta Release 4.

# General Multiplayer behviour
The game automatically checks if a client has the same game version and mods loaded. If one or both are different the game automatically disconnects from the server game.
If a client doesn't have a map the game tries to send the map to the client. This only works if the client doesn't have a map or map script with the same name in the given folder of the server else the client is disconnected from the server.
Quicksaving and Quickloading as well as Console commands are disabled during a multiplayer game.

# LAN/VLAN-Multiplayer
This is how to setup a Multiplayer Game without a Gameserver, which is mostlikely a LAN or virtual LAN Game.
1. Go to the Multiplayer\Lobbymenu by clicking on the Multiplayer Button.
2. Press the Host Game Button to Host a Game. Select a map and game rules as usually. Currently the Host and the Client need to have the map in the game folder.
3. After the Host enters the player selection screen. A Client can join the game using the Join Adress Button. You can enter either a IP-Adress or a Hostname-Adress. Commander Wars uses Qt's Network-Name-Resolution. See for more details [Qt Connect To Host](https://doc.qt.io/qt-5/qabstractsocket.html#connectToHost)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay30.png)
4. Select who plays which player and which CO etc. Some actions are only allowed by the Client or Host. The Functions are disabled on the given side to avoid any confusion.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay31.png)
and a screen with Chat...
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay32.png)
5. A client who doesnt own a human player will be automatically disconnected from the game in the player selection screen.
6. All Clients need to select that they're ready to start the game.
7. The server starts the game and a countdown starting from 5 seconds shown in the chat window starts.
8. The game starts and waits for all players to be ready. The first player or Ai can start playing the game once all players are in the game. 
9. A waiting for player popup will be shown while not all clients are ready
10. A forced disconnection on a client or servers closes the game immediatly for now. 
-> TODO add proper shuting down with save dialog.

# Loading and Saving during a Multiplayer game
You can save a game at any time during playing a multiplayer game, similar to a client game.
Note: A game is only stored at the client or host who wants to save the game.
* Loading a save game go to the multiplayer menu.
* Select host a game
* Select the Load Savegame Button and selecet the savegame-file you want to play
* All players can now join the game just as normal. The only difference is that you can only change who plays as which player but nothing else. 
* Start the game and have fun. 👍 
# Disclaimer
This page deals with the current multiplayer support, which is currently under development.
This feature is not released nor has it a planned release date. 
I hope the initial version is ready for Beta-Release 3

# LAN/VLAN-Multiplayer
This is how to setup a Multiplayer Game without a Gameserver, which is mostlikely a LAN or virtual LAN Game.
1. Go to the Multiplayer\Lobbymenu by clicking on the Multiplayer Button.
2. Press the Host Game Button to Host a Game. Select a map and game rules as usually. Currently the Host and the Client need to have the map in the game folder.
3. After the Host enters the player selection screen. A Client can join the game using the Join Adress Button. You can enter either a IP-Adress or a Hostname-Adress. Commander Wars uses Qt's Network-Name-Resolution. See for more details [Qt Connect To Host](https://doc.qt.io/qt-5/qabstractsocket.html#connectToHost)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay30.png)
4. Select who plays which player and which CO etc. Some actions are only allowed by the Client or Host. The Functions are disabled on the given side to avoid any confusion.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay31.png)
5. A client who doesnt own a human player will be automatically disconnected from the game in the player selection screen.
6. Todo
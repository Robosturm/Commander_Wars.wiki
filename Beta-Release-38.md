Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_38_0_Build7

# Bug fixes
* Fixed counterdamage with 0 no effect didn't reduce ammo.
* Black bombs now use the correct amount of fuel
* Olaf is no longer able to move over illegal terrain during rain
* Improved AI building of anti air units against fighters and bombers
* CO units deleted by an oozium can nbow be redeployed instead of eating the whole CO
* fixed very rare crash when the AI tries to find rocket targets
* fixed multiplayer save game handling and improved player selection drop downs
* fixed very easy ai not attacking with units with infinite ammo
* fixed deleting a co unit in the map editor creating a crash
* fixed wrong folder selection when going back from a selected map
* fixed map start calls not happening as intended
* fixed normal AI value making the AI probably 10 times more passive than it's intended. Again if someone wants to improve the initial AI values feel free to volunteer.

# New features
* added option to create animations that are not on a map tile and appear instead on a fixed screen position
* added option to enable the map grid while playing a map previously only available in the map editor
* maps are no ordered alphabetical again
* added option for modifying action and build lists of enemy CO's
* all base functions of cO's units etc. are now deleted and are only provided as an example in the folder: general/*.js. This reduces the calls to js by the AI etc. and improves the performance of the game. This change is compatible with modsa already created. So don't panic.
* added more options for modding fog into the game
* added callback onWeatherChanged to terrain
* improved linux image creation and deployment. Thx Mayuri


# Other
* Upgraded to Qt 6.8.1


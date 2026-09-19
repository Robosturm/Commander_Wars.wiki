# Beta 12

Released:
https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_12

## Features
* Resizing a map in the game editor
* added links to wikipages. Clicking on a terrain/unit etc. no directs you to the given wikipage.
* changed opengl shader programs from oxygine implementation to qt implementation
* changed how units get trapped when using teleport tiles. Units reveal the trapped unit and won't move over the teleport tile. On top moving over teleport tiles doesn't grant vision contrary to moving over other tiles.
* enabled multi language support
    * added clipping of texts to multiple positions
* initial replay a game option
* added better support for multiplayer games using savegame exchanges. Added permanent day screen block option to deny vision on the other player units added save and exit option to the permanent day screen block.
* updated some unit texts to get more infos for some units.
* added option to nickname your own units. Shown to everyone
* added option to disable/close a player on a map allowing you to play a 3 player map as a 2 player map.
* added perk system now you can modify your co's by choosing perks for each co making them more effectiv in battle. This is the same system as you can find in AW DS where it is called skills. However not all skills from there are in the game and you may find some new ones instead.
* koals d2d and powers are now effect by desert paths/roads (buffed him)
* enhanced flare animation (Thx to Everglass here)
* added option to duplicate events and conditions in script editor

# Multiplayer
* added security checks to verify host and client have the same game version and mods. -> creating a hash over all used javascript files.
* fixed several possible crashes when starting or finishing a multiplayer game
* fixed surrendering a game in multiplayer games
* added sync checks to verify if host and client game are synchron
* added option for client players to leave the game after getting defeated or surrendered without stopping the game when playing with more than one player (Doesn't apply to the host of course)
 
## Modding
* added support for none co/building/unit etc-scripts in the respective folder start the file with two _ e.g. __Custom.js
* added modding support for the ressource folders cursor and objects.
* changed how folders get loaded to have more things avaible when a mod gets initialy loaded
* added version control for mods for multiplayer game. Just add "version=String" to the mod.txt file String=is any string you want for version i recommend to use the normal versioning Main.Major.Minor
* added option for 0 or negativ vision. Resulting minimum vision is 0.

## Bug Fixes
* fixed wrong usage of QTcp-Clients when closing connections leading to crashes.
* fixed open gl updating when resizing the window
* fixed missing explosion sound for transportplanes explosions
* fixed some interactions with trapping and moving through units having a unit with 0 vision range
* fixed sandstorm + desert making an artillery a direct unit.
* fixed several possible crashes when starting or finishing a multiplayer game
* fixed surrendering a game in multiplayer games
* fixed some actions not working as indended in multiplayer games
* fixed delete action was shown eventhough you had no units to apply it on
* fixed a bug where the game won't start when using custom co styles for a modded co and disabling the mod afterwards for a time. -> swapping back to the mod restores the old selected styles now as well
* fixed a bug which didn't snychronize multiplayer random maps when joining the lobby making it impossible to play random maps in multiplayer
* fixed a bug for multiplayer games when starting the game with a single co resulting in a crash

# Beta 11

Out now get it here:
[Commander Wars Beta 11](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_11)
## Features
* changed when stealthed units are attackable. -> removed indirects from attack list and added a callback so the behaviour can be modded/changed.
* added an option to disable co specific units in the rule selection
* increased ai speed for larger maps. Improved what and how the AI builds units
* improved moving and zooming the map during ai turns.
* Game Rule Vision block during fog of war you can now enable vision block so mountains forest etc. Reduce how far a unit can see. Since you can't see over a mountain can you?
* in case of crashes or other weird events the log output is streamed into the file console.log
* Random Map stuff
    * random maps generation added option to select the starting base size.
    * Added option to select different random map generators. 
    * Added option to add custom random map generators.
    * Added option to select how much stuff a player owns at the start of a random map
* added more maps from Advance Wars Darc Conflict -> Thx to Everglass for his work here
* added script variable support for ingame script and campaign editor

## UI
* highly improved drop down menus now overlaying panels instead of partly hiding. Auto selecting if the drop down list is shown on top or bottom
* added an leave question box to the map editor, script editor and campaign editor to prevent loosing data by missclicks
* added an 1min autosave function to the map editor -> maps gets save under autosave every minute
* Unit status icons got an update. Thx Fairy for all the work here.
* tooltips are disabled while typing in a message box
* replaced all fonts with a more fitting one and removed upscaling of fonts
* updated co-selection
* updated several ui-things enjoy them.

## Modding
* stealth attacking mechanics got moddable. Default is direct units can attack ground(infantry, hovercraft, ground) units and air units air units and ships ships.
* Added option to get the type of an AI/Human controlling a player. Not recommended to use unless you tested it works as intended on multiplayer games.
* Ranking system got moddable check out the file UNITRANKINGSYSTEM.js in the general scripts folder.
* moving animations can now be a single row or 4 rows to work or not existing (hopefully trhe not existing part works. :D)
* added min range modifiers for units

## Bug Fixes
* AI usage of unloaded units that can move this turn
* crash when having a map with War of Shroud as default fog rule.
* fixed visual glitches when rotating or flipping a map in the editor. removed units and parts of buildings remain visible eventhough they don't exist
* fixed visual glitches happening with replaceTerrain events
* fixed visual glitch with removing dialog lines in the script editor
* fixed some issues when playing a map with co's not available in the current setup
* fixed some visual glitches happening when scrolling in a panel
* fixed a bug appearing with Adam, Conrad, Graves, Mary, Minamotot, Nana, Roboandy, Sabaki, Sanjuro, Sasha, Smitan and Sophie and their Powers or Superpowers
* fixed information key not working probably in multiplayer games
* fixed some handling with switching maps made with different mods
* fixed a bug in battleanimation impact duration
* fixed a bug with information revealing hidden information to the player. -> Giving hints about hidden/stealthed units


# Beta 10

Get it here:
https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_10

## Features
* added option for multiple configurations for victory conditions
    * Elimination can either be selected for single player or as team. Removed the restriction of counter attacks
    * Capture Victory can either be selected for single player or as team.
    * Turn Limit adds the option to select the victory team after the time is up.
* improved ui layout for the map preview during map selection
* improved ai usage of stealthing
* improved what the ai captures. Highly increased priority on hqs
* added multiplayer chat -> with option to send a message to specfic players or teams.
* added images to the dropdownmenus in script events instead of using internal strings
* added first co specific units for Andy, Brenner, Waylon, Lash, Napoleon
    * Kirovs low spead but high defense bomber
    * Repair Tank repair units for free.
    * Neo Spider Tank a tank that can move over mountains and most terrains easily -> credits go to Everglass here
    * Iron Shield Generator which is a supportiv unit given a unit an high defense boost for a turn
* Fog of Shroud Play Fog of War with a complete stealthed map at the start. You reveal terrain with your units vision range. But you can't attack or capture stuff that is inside the black shroud. This adds an explore part to Advance Wars 
* Map-Scripting
    * added condition for terrain destruction
    * added event for playing cool animations
    * added event for modify units hp, fuel and ammo. So you can create heal damage or refill events
    * made current co of a player selectable for script dialogs
    * added terrain modification as script event
* added battleanimations for most metal army units

## Modding
* Units got postAction callback gets called after an action for this unit has been performed. This allows you to create units which autohide in forest or similar stuff.
* Units getBonusOffensive callback. Here you can modify the attack boost for a unit based on position or defender etc. Similar to the CO callback.
* Units getBonusDefensivecallback. Here you can modify the defence boost for a unit based on position or attcker etc. Similar to the CO callback.
* Units postBattleActions callback. Here you can do unit specific things after a unit attacked or got attacked based on damage or the defender/attacker stats.
* renames ACTION_REPAR -> ACTION_SUPPORTSINGLE_REPAIR
* renames ACTION_RATION -> ACTION_SUPPORTALL_RATION
* AI now uses ACTIONS which start with ACTION_PLACE, ACTION_SUPPORTSINGLE and ACTION_SUPPORTALL for more Information see https://github.com/Robosturm/Commander_Wars/wiki/Modding
* made menu backgrounds, fonts and music moddable.
* added script variables to player object
* added csv support for weapon and movement tables see https://github.com/Robosturm/Commander_Wars/wiki/Modding for details
* removed tons of string lists from co's and replaced them with generic calls. So new units are easily supported by co's. E.g. giving a buff to air units for Eagle or Waylon
* added two new unit types Infantry and Hovercraft to the unit types list.
* added cloaking to units -> similar to hidding a unit with the difference that the unit auto unstealths after the given number of turns. Allows units to hide for a turn etc. Will be used for some special CO-Units in upcoming releases. A unit can be cloaked and hidden stealthed at the same time e.g- submarines etc.

## Fixed
* fixed unable to load flares
* fixed a bug making the ai skip your turn or moving multiple units at once etc.
* fixed co's or units reducing the movement costs over tiles making it impossible to use teleport tiles.
* fixed a visual glitch with tagpower screens.
* fixed sensei's cop and scop description
* fixed ai beeing able to use some actions which couldn't be used in certain situations
* hopefully fixed several bugs when starting a multiplayer game
* fixed amy not getting a discount for heavy hovercrafts
* fixed several weird interactions between changing rules in the editor and playing the actual map
* fixed a bug for the following CO's Adam, Conrad, Graves, Mary, Minamoto, Nana, Robo-Andy, Sabaki, Sanjuro, Sasha, Smitan, Sophie after getting attacked their effects get triggered wrongly or not at all.
* fixed some visual glitches for drop down menus

## Other
* updated from QT-Version 5.12.3 to 5.14.1 increasing stability and performance.

# Beta 9

Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_9

## Features
* added custom terrain style option select a custom terrain image or one of the defaults e.g. to make roads like in precreated Advance Wars Maps.
* added keys for zooming in and out of the map. Check out the option menu
* hovercrafts can now only move to sea or from sea using beach or harbour tiles. Sidenote: you can mod in different movement costs moving from a tile and moving away from it. So something like moving up stairs could be more expensive then moving them down...
* added exporting of aw ds maps.
* added a tooltip system and tooltips to various objects
* added crash report support so instead of dying silently Commander Wars creates a crash log and a crash message. Allowing me to easier locate bugs and fix them. Note: The report is completly offline. So in case you wanna report the bug you need to create an issue on github. It just adds a little bit more information to the report. And gives you feedback on why the game crashed.
* added victory rule elimination kill the given amount of units before your enemy does. The first player killing the given amount of units wins.
* added a damage log to the game showing you what attacks happened during the game. Click on an empty field and select attack log for a cool info screen.
* added ingame script editor conditions for when a specfic unit reaches an area or when a player reaches an area.
* added mod options to buff a unit for n-days. Take a look at addOffensiveBonus, addDefensiveBonus etc.
* rearranged script editor ui to be more suitable for smaller screens.

## Bug Fixes
* fixed mech movement over desert and snow mountains
* fixed vision range during unit movement mainly when an infantry moves down from a mountain.
* fixed repeating weather start sounds
* hopefully fixed damage charts for awdc and ds mods....
* fixed capturing oil rigs
* fixed several visual bugs
* fixed sami boost for black boats
* fixed movement of ooziums for the ai
* improved canceling actions for humans
* fixed commas in script dialogs
* fixed showing of co zones after unloading a co unit
* fixed damage numbers for overworld battles
* fixed unloading and loading of units for sea transporter on bridges -> it's no longer possible
* fixed a bug allowing to deploy multiple CO Units of the same CO when using transporters
* fixed some rare bug in the path finding system leading to wrong shown movement ranges
* fixed unloading of units beeing always in the order of getting loaded....
* fixed a visual bug with visibility of ration icons during fog of war
* fixed crash when using teleport tiles on maps
* fixed IK-486-B7 getting is indirect attack boost while moving direct units.
* fixed ai endlessly firing with Smitan
* fixed Alexis Superpower added more info text to her power descriptions as well
* fixed AI unable to use transporters
* fixed buildings getting auto captured by allies after capturing an hq
* fixed Smitans offensive bonus not getting applied and fixed a memory leak in his code.
* fixed correct loading of vision when a unit has moved this turn.

# Beta 8

Get it here: [https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_8](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_8)

## Features
* added better CO-Description to show which effect is always active and which is only active inside the CO-Zone.
* made multiturn pre planer amount of turns changeable
* made CO-Unit function remove units from buildlist.
* made CO and Unit-Bannlist storeable
* made meteors placeable on sea like in advance wars dc
* added Auto Capturing. Infantry Units that capture a building and didn't recieve a command this turn, will automatically continuing capturing the building.
* added option to only show battleanimations and skip all other animations
* added a victory rule allowing you to win if a certain amount of co units was lost by a player. Default this rule is set to infinite
* made what the normal ai builds changeable for a map
* added background image support for dialogs
* added map editor option to preload units to transporters
* improved path finding for ai against black hole buildings and aurora cannon
* added option to prioritize where the ai moves units during moves that are more than the current turn ahead
* reworked random weather generation. Random weather is always created at the start of a day and last for the day so all players have the same weather. Making it more balanced/fair than the Advanve Wars Version. If a CO like Olaf changes the weather during the day "God damn Olaf why?". After the end of the effect e.g 2 days later the weather returns to the weather at the start of the day Olaf changed it. Giving each player in most cases the same amount of turns with the same modifications...
* added weather forcast you can turn this feature of during the rule settings if turned on the game shows the weather for the next days on the right info bar.
* highly increased ai speed by reducing the complexity, js-calls in the a-star search algorithm
* added the Darc Matter Leader Yukio to the game
* reworked oxygine resulting in a removed SDL and third party 32 bit dependencies. CoW can now be build as a 64-Bit Exe and is easier to be maintained in the future
* added Oil Rigs to the game. They give you 3 times the funds of a town like mines and can only be placed on sea tiles.
* give black boats the option to capture buildings so they can capture Oil Rigs
* improved the option to edit when the ai uses co powers take a look at the general/co.js scripts and co's like eagle. If you wanna improve when the ai uses a co power of your custom co's or the default for the co's.

# UI Improvements
* added cool borders to the weather and co faces on the right info bar.
* added new cool beach tiles
* added dived submarine battle sprites. Thx Fairy for your work here
* reworked co-selection it's now a lot cooler than alphabetical order...
* reworked ingame menu positioning and layout for multiple rows and made row count editable

## Bug Fixes
* fixed sound system replaying the same sound at the same time creating weird sound effects.
* fixed ingame game info about units lost
* fixed minor visual ui bugs
* fixed a bug which prevents the AI from using COP or SCOP for the second CO.
* fixed a bug crashing the game when loading a game with a unit that has a multi-turn action active
* fixed unloading algo for infantry units for normal ai
* fixed a visual bug for co and unit bannlist
* fixed and improved how and what the normal ai builds. Several fixes for the scoring function
* fixed co power usage when a second co is active and fixed a deadlock for the ai using super co powers.
* fixed a bug allowing only Multiplayer-Games to be played without mods. Now you can play with your Mods or the Commander Wars ones against anyone with the same mods.

# Beta 7

Released get it here [Beta 7](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_7)

## Features
* swapped weather icons. Thx Guradian Tempest
* added seperate value for changing the battle animation speed
* reworked the scaling function used to calculate the animation speed to be more linear.
* moved co banners to the game resource folder to make them moddable.
* changed tag search to only return tag entries on the wiki page
* changed buildlists to be default all avaible unless you changed them in the editor
* added better ip-info for multiplayer games
* more maps
* added more detailed mod description
* added fill cursor for the map editor
* massive image upgrade improving the quality of most sprites of units and buildings by miles.
* made ai attacking terrain editable
* added co bann lists. Applies to random co selection
* made ai decision trees moddable by beeing able to add more data to the predefined setup. Mainly useful for custom co's you wanna add
* added damage info text when attacking a unit with battleanimations turned off
* added watermines
* highly reduced sea unit costs. They can't move are always stealthed and explode when an enemy unit is close to them at the start of a turn
* changed cannonboat to be unable to transport unit and place watermines instead
* made transport planes to only unload units when it's on a street or airport. Credits go to Fairy here.
* added a empty co's for each faction so you can play with different army art styles. Credtis go to Fairy here.

## Bug Fixes
* fixed road movement costs during snow
* fixed a script variable bug returning floats as int rendering sanjuro's D2D kinda useless.
* fixed a game crash when joining a co unit or to a co unit
* fixed a game crash when only one co is present with co-units
* fixed unit models shown for hidden units
* fixed unloading units in some rare scenarios. Thx XnKradst
* fixed weird battle animation impact with Sabaki healing against indirect units
* added several nullptr checks to make the game more stabke
* fixed several minor ui bugs

# Beta 6

Get the release from [here](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_6)

## Features
* enhanced audio control to specifify start and end points for looping audio
* added mouse wheel scrolling support to several windows.
* added mouse go back support when clicking outside of the ingame action menu
* improved mouse and key input
* added ingame wiki
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay49.png)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay50.png)
* Fog of War System has been extended and no works like in Advance Wars DC\DoR this means fields that get seen during movement or were seen at the start of a movement are visible for your whole turn.
* added and improved some editor options.
    * added copy and paste option
    * addded undo and redo option
    * added current cursor size as a cursor on the map
* added battle animations [Battleanimation Documentation](https://github.com/Robosturm/Commander_Wars/wiki/Commander-Wars-Battleanimation-System)
* changed default random weather distribution (Sun has now a higher chance to appear compared to all other weathers as default)
* Scripteditor
    * Conditions
        * added condition for when a unit gets destroyed
        * added condition for when a building gets destroyed
        * added condition for when a building gets captured
        * added condition for when a player is defeated
        * added condition for when a player kills a certain amount of units
        * added condition for when a player owns a certain amount of buildings
    * Events
        * added event for increasing a players funds
        * added event for gaining or loosing power bar stars
        * added event for changing the weather
        * added event for changing the buildlist of a player
* added surrender option to game
* added confirm screen before exiting a game
* added delete unit option to the ingame menu's
* added gates to the game buildings which can be destroyed and only passed by allied units. Very Cool for some more map design options
* balanced julia removed global effect of equal damage independend of hp. Activates on cop/scop globally.
* custom co styling style a co the way you want
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay54.png)

## Bug Fixes
* fixed a memory leak during fog of war
* fixed game crashing when the ai captures a hq
* fixed map editor not clearing units when loading/changing a map
* fixed fighter damage table link
* fixed a bug happening with 0 fuel leading to infinite movement range
* fixed a bug which refills air/sea units fuel instead of destroying them
* fixed loaded units not beeing visible after loading a savegame.
* fixed a bug making buildings not placeable on snow and desert
* fixed that ai doesn't consum fuel for movements. xD
* minor visual pixel fixes
* fixed that piperunners could'nt move over pipestations.
* fixed the weather duration after a player got defeated -> same weather was too long.
* fixed that rockets can't be loaded onto landers or transport planes
* fixed vision share between allied players
* fixed ammo usage when attacking buildings or terrains
* fixed of not beeing able to place plasma on sea tiles changed spawning of terrain when plasma gets destroyed

# Beta 5

Get the release from [here](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_5)

## Features
* added CO Varlot: He reduces income from captured buildings (only own infantries). **COP:** Increased Capture rate and gets some enemy income. **SCOP:** Troops get healed enemies pay for it and overhealing increases the firepower.
* added CO Amy: Her hovercrafts are extremly powerfull and reaf costs are reduced to 1. **COP** Increased firepower for hovercrafts and increased movement range and reduced hovercraft costs. **SCOP** Her defense raises and during attacks her units are pretty much invincible.
* added CO Xavier: Units get max luck on low HP. **COP** His troops deal increased luck damage. **SCOP** His troops get firepower for each friendly unit nearby the unit that gets attacked.
* added terrain types snow and desert. Snow tiles have higher movement costs while desert tiles reduce the firerange of units. So take care where you fight. ;)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay41.png)
* added option to add victory score limits for calculation in the editor. Now you can say what time you need for an optimal score. If you enter nothing the game will auto calculate those limits based on the map size.
* refactored some units (Black Boat, Black Bomb, Cannonboat) -> reduced movement points, or reduced explosion effect
* refactored infantry reduced cost but enhanced damage taken by all units to avoid spaming them
* moved end turn and swap co's option to the bottom of the menu instead of the first entry
* removed move arrow from already moved units to avoid confusion
* replaced Advance Wars DC Unit sprites with Advance Wars DS ones for the core also replaced all other 2/3 sprites with the zommed out ones of Advance Wars DC
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay42.png)
* added a pure visual mod to bring back the removed 2/3 unit sprites if you love those more.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay43.png)
* improved unloading menu for units. You should do nearly no input now compared to the current solution.
* reworked damage and movementtable design making it way easier to add and mod in units. Also allows mods which add units to be combined instead of being exclusive.
* sweet ingame information about terrains and units
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay44.png)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay45.png)
## Bug Fixes
* fixed lacky mouse -> some forward propagation was a little bit to much
* fixed some handling in the item menu. visual and key port -> removed mouse locking
* fixed a bug which allowed human players to buy too expensive units.
* fixed an army namings bug in the player script resulting in unloaded HQ's in the editor.
* fixed fog of war handling with buildings and animations -> must be neutral when hidden.
* fixed how fire work as well as radars. -> space for a new building for increased unit vision xD
* fixed an issue in the option menu not giving the correct default for screen mode
* fixed an issue which made savegames broken when ending a turn. You can use those savegames now. :)
* fixed where the mouse cursor appears after a command requires you to select a field. 
* fixed/enhanced multi lined dialogs -> next step just finishes lines in fractions of two instead of the complete dialog. The dialog also pauses each two lines of text. :)
* fixed priority of the action menu it's now on top of all ui's during game -> the menu doesn't scale with the map zoom level anymore.
* added auto scrolling of the map to the game
* fixed fonds to funds
* reduced animation speed for idle units and buildings
* fixed sea sprite
* fixed tutorial typos. Thx Koopanique for doing that
* moved units in front of buildings which overlaped to the top terrain -> making them more visible

## Other Stuff
* updated the Infrastrucure Wiki
* changed all text inputs  to html style. So now you can mess around with multi colored text in descriptions.

# Beta 4

Get the release from [here](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_4)

## Features
* CO Alexis: Her buildings can repair units around them. Her COP gives her buildings another healing boost and increases firepower. Her Scop additionally deals damage around buildings and heals her and gives firepower.
* CO Rattigan: He gets offensive bonus against multiple units. His COP gets movement points and increases his attack bonus against multiple units. His SCOP deals 1Hp damage and furt+her more increases his day to day.
* CO Cassidy: She deals more damage against units wiht less hp than her own. COP increases the effect while SCOP deals 1HP damage and further more increases the damage boost.
* CO IK-486-B7: His direct units can deal indirect attacks with reduced firepower if they don't move. His COP increases the indirect firerange when not moving and raises his defensive. His SCOP is basically an upgraded COP.
* CO Adam: Units get Defensive when destroying enemies and loose additional firepower for hp lost. His COP increases movement range and firepower and he gets a bonus offensive when he destroys an enemy for the next attack. His SCOP gives him more firepower and he can move a unit again if it destroys an enemy however the firepower of that unit sinks and the next unit which attacks gets an additional firepower bonus for this turn.
* adding a normal ai to the game. The normal ai is consistenly beating the very easy ai on semi even maps. So have fun with a stronger challenge. Most time of this release have been spent here.
* Advance Wars DS CO-Mod. Please report any wrong values for offensive or deffensive for the aw ds co's. 👍 
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay36.png)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay37.png)
* upgraded the modding system so you can reuse code of the original game without copying it. Should have been done earlier :(
* added screen support down to 800 / 600 with some downsides on perfect useability.
* added scrolling buttons/area to the map editor for terrain/ building / unit selection which exceed the sidebar area.
* added building of temporary harbours and airports with apc's
* removed transporting of motorbikes from t-helis and apc's.
* reworked global effects of co's removed buffs from all co's which don't have a negativ effect like max. Buffs are still active inside the co-zone.
* added an Advance Wars By Web Map Importer. Export a Map from Advance Wars by Wep into a text file as described there. Than open the map with the import aw by web button in Commander Wars. Note since Commander Wars follows the more strict rules of the original Advance Wars Game for placing terrains like reafs or pipeline welds some maps may differ from the orginal version on advance wars by wep page since those terrains will be replaced with plains or a sea tile. -> Save the map and have fun playing Commander Wars with your most loved Advance Wars By Web Maps.
* added large unit sprites for the advance wars ds factions to the lower right info screen. Enjoy the classic unit sprites. Note not all are perfected created -> i'm happily accept sprites for them.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay38.png)
* Advance Wars 2 Normal Campaign Play them inside Commander Wars and enjoy the campaign one more time. [Flak Attack Video](https://www.youtube.com/watch?v=0B8vStEq_ro&feature=youtu.be)
* added Advance Wars 1 Normal Campaign. Can you get to The Final Battle vs Sturm?
* predefined build lists for the different advance wars games added
* labors can now produce ooziums nay the blob begin
* added round timer to the game
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay40.png)
* added rule selection to map editor
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay39.png)
* added increasing co-power costs to the game
* [Ingame Script Editor](https://www.youtube.com/watch?v=jLl86bIwYnI&feature=youtu.be) **Sidenote:** This editor will never allow you to do everything possible when writing an actual javascript but it. But it allows none programmers to add basic scripts to the game. New Events and Conditions will be added when requested via the Issues/Feature-Tracker
# Bug Fixes
* fixed a bug with the co information screen during a game when a player had no co's -> crashes the game cause of a nullptr
* fixed a bug for smaller screens than 1152 / 768 which crush the optionmenu
* piperunners were not attackable. Added damage tables to all mods and the core game. Whooops
* fixed movement costs for temporary buildings from infinite to 1 xD
* fixed a bug in the path finding system for units leaving to less movement than actually possible.
* fixed cannon boats not able to load infantries like in advance wars darc conflict
* fog of war fix for air units
* and a lot more

# Beta 3

Released

## **Features**
* CO-Zone incoming here are the new CO's for Beta Release 3 mostly all Advance Wars Darc Conflict CO's: Caulder(DM), Tabitha(DM), Penny(DM), Will(AC), Lin(AC), Brenner(AC), Isabella(AC), Greyfield(TI), Waylon(TI), Tasha(BD), Gage(BD), Forsythe(BD), Meiyo(GS), Mary (AC), Nana(PF), Mina(PF), Julia(DM), Aira(PF)
* **Sidenote** the Advance Wars DC CO's have been slightly changed mainly getting a COP and a SCOP check them out.
* Penny got a nice SCOP giving her a couple of buffs depending on the new weather.
* Caulder got a COP and SCOP and his units get an offensive debuff outside his CO-Range.
* Forsythe got a COP and SCOP
* You don't like to have a unit in the game or want to create a challenge by disabling strong units or you want to to forbid the ai to build certain units to improve how it plays a map. You can do that with the build list feature.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay19.png)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay20.png)
* What does this CO again? How strong are his units and what the hack does his CO-Power or Superpower do?
Here comes the answer with the CO-Info Dialog avaible during CO-Selection and Ingame play.
**Note: The data for units is always based on beeing in the CO-Zone of this CO. The Units may be way weaker outside the zone.**
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay21.png)
* Enabled Unit Modification in the Map editor.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay24.png)
* Added predefined unit AI-behaviour. These behaviours override the normal actions the ai would give those units
The following options will be avaible
1. **Normal** the AI has full control over the unit
2. **Offensive** the unit will move to the nearest target and will attack it.
3. **Defensive** the unit will only attack if a unit comes in fire range. It will move to the target location and attack the enemy else it will guard it's current position
4. **Hold** the unit will never move or leave it's position but it will attack units that come in fire range. 
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay23.png)
* Added Animation Options to Optionmenue -> implemented an animation speed as well you can go up to 100 times faster animations which basically equals animations off.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay22.png)
* ai now supports oozium movements
* ai now supports black bomb movements
* air craft carriers can now produce waterplanes
* you can now modify players in the editor. The option can be found under editor commands
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay25.png)
* added Author and Description Field to the map editor and the map selection menu
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay26.png)
* We also got some news from the modding front. The new beta release will ship with a Advance Wars Dual Strike unit mod. This mod changes unit costs, movements, fuel, ammo, damage etc. to Advance Wars Dual Strike.
* Added Advance Wars 1, Advance Wars 2 campaign maps (without scripts) and Wor Room Maps to the build.
* Key support added. You can now play Commander Wars using your keyboard. Check out the ini-file for more details or the option menu to change them with out knowing those god damn sdl key codes. **Note** Not all Keys are supported cause i'm to lazy to write a translation for all keys in the settingskey object.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay27.png)
* added Gamescripts to the engine take a look at the [Game Script Documentation](https://github.com/Robosturm/Commander_Wars/wiki/Game-Scripts)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay28.png)
* added victory rule capture race. The first player capturing the given number of buildings wins. ;)
* added auto end turn option to the game. Disabled by default. Enable it in the option menu.
* When do i win this map again? Wonder no longer i added a victory rule information dialog, which shows you all active victory conditions and the current progress for them.
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay29.png)
* added save and exit button to the top of the game menu allowing you to save or leave the game at any time :)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay33.png)
* You want to play Commander Wars but don't want to create a Map? Worry no more Commander Wars adds a random map generator check it out and play awesome random maps
Select the generation options. Note same settings with the same seed will always generate the same random map. ;)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay34.png)
An example:
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay35.png)


## Map Import Support
* i didn't test all import functionalaty so please report any bugs you may find with the import-functions.
* added import support for *.aws maps created with AWSMapEditor by Joao Pedro S. Francese. The Tool can be downloaded here [AWS-Map Editor](https://advance-wars-series-map-editor.software.informer.com/1.0/)
* added import for *.aw4-maps created with the Advance Wars DC\DorR map editor created by St Johnston (according to my old CoW-Code). I couldn't find a link to the tool, but if you still have the editor or some files you can import the maps to Commander Wars.
* For old Commander Wars Maps you can export them to the .txt Format and Import them in this Commander Wars Version.

# Bugfixes
* selecting the second co always changed the first co -> only random co was selectable here :(
* minor or major ai improvements mainly updated the files for decision tree generation to fix some inputs which resulted in the ai building nothing.
* fixed an ai bug with conrad not attacking units. Due to virtual damage calculation leeading to negative damage with his excact damage passive.
* fixed a bug which lead the ai to don't finish off units with nearly no hp after CO-Powers like Hawke or Sturm.
* fixed a bug which calculated the defense of a unit based on the attacker position instead of the defender position for co-unit buffs.
* fixed a bug which only allowed you to select income modifiers of natural numbers instead of floating one's. Whoops.
* fixed a bug for co-units which did treat the co-unit to be outside the co-zone when moving and attacking with the co unit
* fixed ai priority system for finding targets that aren't reachable this turn.

# Beta 2

Release Coming is online and can be found here: [Commander Wars Beta 2](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_2)

## Features
* New CO's Sonja, Napoleon, Roboandy, Epoch, Sophie, Sabaki, Peter, Melanthe, Graves, Minamoto, Zandra, Ozzy, Smitan
* Very Easy AI -> can build units, attack, caputure, use powers, build co units, use transporters and use some black hole buildings. On top of that it can be modified by changing the aidata in the resource folder -> see [CoW Decision Trees](https://github.com/Robosturm/Commander_Wars/wiki/Self-Learning-Decision-Tree's-for-AI)
**Note: Playing vs the AI the first time requires some seconds before the game start due to learning the decision tree the first time. Afterwards it's loading the learned tree unless you modifiy the training data.**

* Black Hole Buildings + Volcan
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay6.png)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay8.png)
* Cool Ingame Info Bar 
* Containing a Minimap
* Player Stats and Weather
* Unit and Terrain Stats
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay5.png)  
* Option Menue
* Enabling and disabling Mods Ingame and 2 Mods for demonstrating. How to Mod Commander Wars
* Advance Wars Darc Conflict Damage Mod which changes Cow Damage Table to AW DC table 
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay7.png)
* Advance Wars 2 Sprite Mod -> changing back to the sweet nice old AW 2 sprites we all love
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay17.png)
* A nice option menue for modifying some ingame options -> please tell me options you're missing and i may plan them in into one of the feature releases
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay16.png)
* And a sweet credits menue for those who did some stuff for the game and for the upcoming one's
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay18.png)
* Enhanced CO Selection with more Intel about the CO
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay9.png)
* co dialogues
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay10.png)
* co power animation
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay11.png)
* some one told me getting no rewards for playing is boring so here we go and get a victory screen with some game intel
A those graphs look beautiful
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay14.png)
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay12.png)
And if you win you get even more... Okay also if you loose...
![](https://github.com/Robosturm/Commander_Wars_Images/blob/master/Gameplay13.png)


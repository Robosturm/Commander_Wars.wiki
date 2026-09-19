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


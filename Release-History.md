# Beta 22

Can be found here
[Release Beta_22_7](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_22_7)

Patched version from 20.03.2022
* Upgrade to Qt 6.2.4
* Fixed crashes related to multiplayer playing --> Timer timeout
* Fixed animations not skipping correctly under certain conditions
* performance improvement for loading/creating maps. Average increase is around the map height. So a map with 20 height will load or generate 20 times faster
* ai performance improvement --> several step by step memory allocations have been reworked to one large allocation making everything a lot faster
* fixed a crash when loading a game vs the ai
* increased the responsive to key/mouse events in several locations
* fixed some visual glitches. Looking at weird health bar pixel during battle animations.
* added some tweaks for where the ai produces unit. You shouldn't be able to abuse missile logs of airports for example
* ai should build more units which can attack units the ai has not a lot of units to fight against e.g. anti-air units
* fixed an issue with joining multiplayer games with custom mods
* fixed an issue with joining multiplayer maps with different os due to line ending problems. in the script files 
* and some minor tweaks  and improvements

Patched version from 10.03.2022 contains the following changes
* Fixed a crash for the ai when playing on maps with multiple islands
* improved map scrolling etc. during ai turns
* fixed custom player colors not loading correctly
* fixed visual glitch related to the map editor
* improved ai speed
* small ai adjustments on what to build and when
* adjusted heavy tank/megatank stats slightly
* changed icy retreat so no player 1 or 2 can escape instead of player 1
* fixed a crash when finishing the one and only CoW campaign map --> Still need someone to add more maps. :(
* fixed a ui bug for updating drop down menus on the fly
* fixed the setting for disabling autosaves
* changed rendering to skip frames instead of trying to repeat them. Mainly improves the performance when placing a large area in the editor


Special thanks for this release go to K'Braid for adding several sounds and sprites

## Incompatible Warning
* map scripts, campaign scripts and mods created with 21.4 or older are incompatible with this version.
See the porting guide further down 

# Features
* more normal ai improvement
    * inlucding join capturing
    * ai should spam less infantries
    * improved ai speed during the attack phase
    * ai will focus on less bases to produce units on maps with a lot of them like aw vanilla maps
    * ai is more aggresiv and passiv at the same time. Depending on the influence of it in certain areas.
    * ai is better at transporting units across the same island and also is more likely to do transport assault attacks
    * ai is better at selecting a good position for unloading troops
* Some mg weapons are less effective vs infantries. Forcing you to either build high tech units or anti-air/recons to one shot them
* Added option to select when supply warnings for units show up.
* added option to mute sound and music maintaining the volumes after unmuting
* added acutal fps support. Mainly useful for smartphones to reduce power consumption
* added support to print the current map into a png file default key F6
* Note all mods and map/campaign scripts from older release are incompatible with this release. 
    * See the porting page for help https://github.com/Robosturm/Commander_Wars/wiki/Porting-Mods-and-Scripts-from-pre-Beat-22-to-Beta-22-or-older
* added more sorting and filtering options for the achievement menu. (Note: mod achievements should update the corresponding achievement creation) 
    * achievement progress isn't lost by this change
* added new battle animation sprites for  amber corona and golden sun (Thx K'Braid)
* added topbar cancel button mainly for touch-screen devices to add an alternativ to canceling via long press
* added damage calculator
* added shadow sprites based on underground, made by K'Braid
* added option to observe a multiplayer game (requires to join while the game is still in the co selection + gamerules need to set to allow observation). Currently no restrictions apply for FoW games.
* added a sound effect when it's the start of a human player. Serving as a notifcation.
* Several minor ui adjustments and improvements
* tank hunters now deal extra damage against heavy tanks, neotanks, heavy hovercrafts and megatanks.
* K'Braid went into the bullet shop and bought some bullet animations. Several bullets and impact animations have been added
* Battleanimation sounds have been improved
* Sounds have an new replay option in terminating previous sounds if needed used for anti-airs firing
* improved sounds/animation replay of watermines
* added a couple of alternate styles for some buildings
* initial version of caulders nest (currently only a visual feature)
* Replays (Note replays of older versions aren't compatible with the new build)
    * Added a Rewind day action
    * Added access to the local info menu and options by clicking on the map --> just like in a normal game
    * Added option to hide/show the replay bar
    * On replay end the game doesn't automatically switch to the victory menu
* added two more zoom out levels for maps
* added a damage table to the wiki
* some icons have been updated. Big Thx to Cairn

## Adjustments
* snipers deal overall less damage to infantries
* heavy tanks got more tanky. Current Unit comparsion: Neotanks are faster less tanky, Heavy tanks are slower but more tanky, Megatanks are the ground power house. Hovercrafts are your river/water assault tanks
* Davis only gets luck or missfortune based on allied units vs. most enemy teams unit count
* All weather co's (minus penny) change the weather for one day instead of 2.
* tank hunters deal supstential more damage against expensive tanks

## Bugs
* fixed some ai calculations
* fixed some co enemy callbacks
* fixed fixed-sprites not loading correctly
* fixed virtual keyboard in board for android and tablet devices
* fixed snow road auto-routing
* fixed condition reading for building captured
* fixed a crash when entering the wiki from the main menu
* fixed multiplayer games with ai
* fixed a bug which allowed playing multiplayer games with different mod version leading to asynchorn behaviour
* fixed a rare multiplayer bug causing asynchron behaviour when starting a game with an infantry on an enemy building
* fixed terrain tile edit feature
* fixed auto color selection 
* fixed sfx not playing on android
* fixed robo-andy's cop/scop not dealing damage on suicide attacks
* fixed the semi global firerange keys 1 and 2 while having a unit selected.
* Fuel can get negativ anymore
* several text fixes
* fixed bm mech battleanimation
* fixed a crash when using edit terrain in the editor on neutral buildings
* fixed music not playing for mods on android
* fixed hachi not able to deploy piperunners on towns
* fixed automatic color selection for armies in the war room

## Modding
* added custom post load option for files starting with 3 _ e.g.  ___Test
* added option to modify transport lists for co's and perks
* mods touching the action_fire.js are highly incompatible. See ai-speed improvement
* weapon type both no means a unit can use the weapon for direct and indirect attacks. If you want to restrict an indirect unit to indirect attacks the weapon type must be changed accordingly. See vanilla indirect units
* added option to make a unit weather immune similar to the co weather immune effect. See ooziums as a reference
* added option to hide units/terrains/buildings from being shown in the editor. Default is getting shown

# Beta 21

Released:
[Beta-Release-21](https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_21_4_Hotfix)

## Features
* added more battle backdrops for certain weathers (Big thx K'Braid)
* overall more animated battle animations for the new factions (Big thx K'Braid)
* added more sounds to battle animations
* added waste as a terrain type
* added new hq looks. Thx HammerGuy
* added improved terrain sprites for several terrains. Thx Hammerguy and K'Braid
* buildings now get a snow effect during the weather snow. Thx Hammerguy
* added a small weather transition animation similar to aw games.
* Carriers now repair loaded units in CoW and AW-DC mode
* updated the initial junk of co descriptions. Thx Creed
* You can now filter for maps in the map selection screen and add filter flags to maps. Note: This doesn't retro apply to maps made before this release. So filtering for bases etc. won't work for them. You can still play them
* added more alternate co skins and more alternate options.  (Big thx K'Braid)
* improved performance for event handling. Highly noticeable on Android. Scrolling the map is now 1000 times smoother
* added initial version of Ion's CO Cairn.
* added an initial version of Davis
* added a new advanced game rule for enabling/disabling reduced terrain defense impact like in the original aw games. Default is on
* campaigns can now be configured to select the color of the co currently selected as first co.
* added support for campaign maps
* ai is more likely to attack with co-units and should be more conservative with them
* Darc Conflicts Creeper has infested Commander Wars stay away from this viurs tile or loose health while staying on it
* The weather mist has been added which creates fog of mist when active if no fog of war was selected.
* added support for gamepads which are supported by xinput. Mainly Xbox 360 or XBox one controllers etc.
* added multiple alternate terrain styles with the help of Hammerguy and K'Braid
* added experimental support for iOS and ubuntu

## Bugs
* Sophie SCOP now works as intended
* fixed some rendering issues for android and pc
* fixed a crash when zooming in and out during ai turns
* AI no longer attacks neutral buildings if it deals no damage to them
* Single HQ Victory Condition now works as intended
* Setting unit build limits now works as intended

## Modding
* calling GameConsole.printObjectDetails allows you to see the functions available in js of an object
* You'll be able to show custom co info stats and show the default unit stats. Or you can disable one of them. By default the normal unit stats are shown. Also the stat changes so icons and texts are fully moddable.
* co.getBuildings now allows for searching for a specific building type
* icon for firing has been renamed from "fire" to "icon_fire" to be able to distinguish the terrain and the icon on wikipages
* hidding in terrain and getting defense from terrain are now to seperate functions
* the default chance for weathers is now moddable for maps which get newly created.
* separated terrain hide and terrain defense for units
* fixed some typos in the general-folder api
* weather effects are no longer loaded automatically you need to call "map.getGameRules().onWeatherChanged();" either directly in the weathers activate function or via an animation call like the vanilla weathers do.
* added option to make a co hide unit ranks and co-zones

## Mods
* Advance Wars Darc Conflict terrains are no longer supported via mod to reduce the overall workload

# Beta 20

https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_20

## Features
* the biggest one of all the changes is support for android devices.
* Tank battle animations are now smoother
* capture animations are slightly faster and the infantry now makes a jump sound, also improved the overall animation to look way way better.
* added co-units:
    * AT-Cycle
    * Siege Cannon long range artillery which gains firepower when it doesn't move
    * Tank Hunter a tank that destroys fuel of attacked units.
    * Intel Truck a unit that can cloak allied units
    * Commando special infantry that gets cloaked in mountains
    * Smuggler recon type unit that can repair for free everywhere and refuel units
    * Logistic Truck a resupply unit that grants money for resuppling
    * Chaperon anti-air unit that can negate one indirect attack on own units per turn
    * Partisan a unit that makes enemy capturing around it a lot harder
    * Hot Tank a recon type unit that gains firepower based on the distance moved.
    * Auto Tank a light tank unit that can attack twice each turn but only move once.
* aw dc campaign is now playable minus the last mission sunrise.
* added option to smaller the ingame menu size 
* added scrollbars to the ingame menu
* added auto adjustments to the ingame menu to go to adding scrollbars if the menu doesn't fit onto the screen
* the minimap in the right upper corner now automatically focuses on the field your viewing. If the minimap doesn't fit in the area.
* improved autosaving and enabled it by default. Maps are saved at the start of every humanplayers turn and override the oldest file. Campaign progress is automatically saved everytime you enter the campaign menu after finishing a map. You can change the amount of backups per save in the options
* Pressing the cancel key or the right mouse key now correctly skips the current dialog and queued animations correctly. Contrary to left clicking/accepting which fast forwards the text to the next break point.
* added preprocessing for mask and images which removes same very rare pixel errors. They have been very common with mods on my android tests
* optimized auto capturing. It now also auto captures if an infantry got no orders and is on an enemy property
* added aw-co mod
* added aw 2-co mod
* added several aw-ds maps ported by HammerGuy. Thx for your work here. 👍 
* added option to disable mouse warping to the next menu entry etc. if you don't like it.
* added a more detailed battle forecast for pc-versions which can be disabled in the options if you prefer the old aw version. Also removed the scaling of the damage info with the map zoom level.
* added the original advance wars turn limit victory rule as capture race
* added a new victory rule letting the player or team win with the highest tech and power score
* some performance improvements.... e.g. achievement menu will be a lot less laggy
* oilrigs can be placed on land
* improved ai speed on larger maps
* added mist of war a weaker version of fog of war.
* several changes to certain co's
* normal ai should be more passive and be better with units when retreating with units
* the map editor got two toggeable overlay grids which should make map creating a lot easier
* several ui's got a facelift
* general performance improvement
* several vanilla mods have been transformed to vanilla features which can be enabled/disabled
    * the unloading mod has been transfered into the game rule "transporter refresh"
    * flares never get the option to move and launch it's flare and the corresponding mod has been removed
    * Sell and Unit Transfer mod have been moved to the vanilla game and those actions are disabled by default in addition the resell value can be adjusted in the rules menu.
    * the debuff perk mod has been moved to the vanilla game
    * awds movement mod. you can now select if ships can move through briges placed on sea tiles in the rule selection. Turned on by default
* added more options for customize how a co gains power
* improved power animations and unit spawnig for yukio and sensei powers
* hovercraft changes
    * hovercrafts can no longer be produced in harbours
    * hovercrafts lost 1 movementpoint across the board. Making them a good choice to start attacks across rivers but a bad unit on open terrain
    * hovercrafts can no longer move freely over sea tiles. Instead the sea tile needs to be in a radius of 3 of a land tile which is treated as a coast-tile
    * the changes/nerfs should give hovercrafts the unique use-case to attack over chokepoints created by rivers but without being overall a better solution than their ground units counterpart
* the rule-selection features an advance checkbox to toggle between the most common rules to change and all available options
* co power gaining can be customized in several ways in the rule selection. Allowing several combinations of aw-dc and aw 1-3 rule sets.

## Bug fixes
* fixed a bug that prevented loading userdata from a previous release when entering the username in the start menu
* the cloack system was in the game but never worked as intented with the introduction of several co units, this has been fixed and the system has been extended
* fixed the loading lists for several co units
* fixed a crash when killing a unit with an oozium
* fixed a bug in how postBattle-Events get called the gotAttacked flag was set wrong here.
* fixed a couple of ui glitches
* fixed war room co selection now only allows you to play with co's already bought
* fixed a crash when using detailed transparent battle animation mode
* fixed colins power not activating
* fixed lost basin in war room campaign not having a victory condition
* fixed some mod handling for required mods and incompatible mod tags
* loosing units by hq victory no longer counts against you in tech score or unit statistics
* ai no longer attacks neutral buildings when no neutral attack rule for the ai is active
* the ai should be less likely to spam transporter units and maintain a more healthy ratio to units deployed on the map.
* fixed a bug leading to sounds being played at the wrong time during animations if the animation speed is greater than 1
* fixed a bug leading to a freeze when achieving an achievement
* fixed ai attacking pipe seams in the aw2 campaign
* fixed several vanilla memory leaks in js and c++
* flares no longer can move and fire a flare rocket
* fixed awbw map importer disliking some pipe welds
* fixed rendering of buttons and the vertical scrollbar

## Modding
* added an additional option to sort the units inside a unit group
* several  previous static information like description, defense stars, vision etc. now get called with the unit, terrain or building which asks for the information. This should further extend the modding options of CoW.
* extended options for action_fire and offensive/defensive bonus. However this makes old mods which changed code in the ACTION_FIRE-script incompatible with this release. Also a lot of bug fixes have been done to functions previously not used by vanilla CoW
* added option to save and read variables to a seperated file
* added option to transform a unit into another one
* disabling the newly added preprocessing for mask images can be done by setting the attribute maskExtend=false for an mask image. This shouldn't be needed
* changed base image size from 24 pixels to 32 pixels. This effects mainly Walking sprites here the scaling doesn't get adjusted automatically and other animations like that of powers. This is a relative simple task by searching for 1.5 in the scripts in most cases and replace it with 2.
* overworld battle animations are now fully moddable
* all action list, loading list functions etc. have been reworked to have an array that can be extended instead of having to mod the whole function making it easier to create cross compatible mods
* you can now check for the luck mode requested by the game for the damage calculations
* added a small memory tracking system resulting in an error message upon closing the game if memory got leaked by one of the current active mods
* a lot of previous hard to mod functions which directly returned an array now return an array which is easily moddable e.g. for actions a unit can perform etc.
* With the change to qt 6.2 the sound effect system got a major rework. Due to this change the interface for playing sounds has changed.
    * Previously the optional argument to the sound folder was needed to be added. In most cases this was "resources/sounds/" This argument has been removed. This effects mostly battleanimations which used an delay for playing it's sounds. Mods with sounds in the battleanimations may not work.
    * The game now caches all sounds during the startup of the game making playing sounds more smoother and faster. Each sound can be cached up to 10 times (might change in the future if needed). By default a sound is cached 10 times. To improve loading speed and memory usage it's recommended to add a res.xml file to custom sounds. See the vanilla res.xml for sounds as a base
* added support for using a matrix as colortable instead of a single table row.

## Other
* error handling should create more specific log messages in the console etc.
* Upgraded to Qt 6.2
* Vanilla resources are now compiled into the exe instead of floating around. You use the console command extractResources() to extract them into a folder if you need inspirations for modding.
* Sounds and music are loaded faster

# Beta 19 

## Released:
Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_19

As usual the list below may be incomplete but the main points are gathered here.

## Features
* added option for selecting perks at random
* added option to save and load a perk selection.
* added an info option to take a look at the current active game rules
* added option to play a map specific music instead of the co's ones via map scripts
* during player selection you can now assign teams a lot faster. If you go for same predefined setups
* added an icon to show if a unit is under the effect of an iron shield or not
* reduced ai chance of moving towards stealthed units via forest or stealth by submarine etc.
* more scripts and map polishing done for the aw-darc conflict campaign
* hachi gives a huge discount on shop items. Prices got highly reduced for a lot of the co's and all skins. 
* a slider of a multislider can now be locked. So it's easier to create the configuration you want.
* random map generators now generate straight lines like rivers less clumby. Also added an option for map generators to change the the chance for straight generated lines.
* improved handling of " inside dialogs you can now use them properly instead of writing \\"
* added screen shake to overworld explosions like mini canons
* added player statistics to the victory screen showing the amount of units build, lost and destroyed.
* added an achievement for destroying meteors.
* added screenshake effects to battleanimations
* added a lot more sound effects to the game and improved some sound effect handling
* added "fullscreen" options for battleanimations which upscale the normal battleanimation. You can still use the old variants.
* added an initial loading screen to the game when starting so instead of getting an unresponsive task commander wars now loads more responsive.
* increased the speed at which the ai builds units mainly when transporters are needed or the map is very large.
* battle animations got a lot more sounds increasing the joy of watching them
* crystals now play a healing sound
* ooziums got the correct move sound
* added costs for units to the wiki page
* animations at the start of turn now happen after the initial day to day screen and no longer happen at once but are queued like in AW. (Still can be skipped ofc)
* added option for scripts to add a permanent or a timed marker on the map to mark a map goal etc. Terrain-Function to use: 
void addTerrainOverlay(QString id, qint32 x, qint32 y, QColor color = Qt::white, qint32 duration = -1, float scale = 1.0f)
* added option for having synchronized building and unit animations.
* added a vanilla mod which allows air units to move through air and sea units and vice versa

## Modding
* replaceTerrainOnly got an additional argument allowing you to not delete the unit on the given terrain
* startOfTurn functions for buildings/co's players units now get called for defeated players when there theoretical turn takes part. This is to allow to clean up things that may have been set via the unit, player co etc. For code that should not be executed for a defeated player you need to check getIsDefeated() for the player. This may affect co's and buildings.
* extended the interface for icon loading so an icon sticks on a unit for a given duration.
* added an option to adda custom fullscreen battle background image. Checkout the game/res.xml
* you can disable loading of the base game music in menu's by calling audio.setLoadBaseGameFolders(false). (This doesn't work during the initial loading screen /starting of the game)
* if you modded some of the vanilla actions it's highly recommended to check for changes in the vanilla version. Since a lot of those actions got sounds or some code for the start of turn queueing of animations same goes for the refuelling via buildings. Ignoring this won't break your mod but will remove new the queueing or sound effects
* added a developer mode ingame commands starting with game:. Now only work once setDeveloperMode(true) was called via the console. This also changes how campaigns can be tested and enables debug console output. (All campaign maps should be playable and co's and map setup can be changed before starting a map). Also the console output level is set to debug.
* added option to mod in air units moving over ground units for example. See https://github.com/Robosturm/Commander_Wars/wiki/Modding-Movement-through-units
* several stats of units like max ammo, max fuel or weapons are now part of a savegame. So you don't need to hack around that anymore. Also those values get loaded depending wether it's a savegame or a mod, so modified units get proberly loaded if the map is loaded with a different mod.
* actions got a new function telling the game if the action requires an empty space or not. By default this is false and only true for loading and oozium movements. Please check your mod if it has actions that need that flag to be true when moving with a unit.

## Bug fixes
* fixed multiturn pathing allowing to cross enemy units. No more sneaking around here
* fixed a very rare crash when clicking on a unit very very very fast. I said stop clicking fast. :D
* fixed black holefactories being unaffected by unit banns. Lash disaprooves this fix.
* fixed a bug making entered text in texbox invisble if the text exceeded a given length.
* fixed changing the random map generator made changing unit spawn chances invisible
* fixed unit shop item working inverted to the intended behaviour
* fixed a bug which caused colors of buildings not always updating
* fixed a bug causing players to select one perk less than setup in the rule selection
* fixed a bug which prevented startOfTurn script actions happening when day to day screen was permanent
* fixed the player and co selection for aw2 mission "great sea battle". You can now correctly select the co's the ai is set to human for player 2 and 3 and they're your allies.
* fixed a minor memory leak when entering the map editor
* fixed a bug that the minimap showed unit positions and captured buildings when a dialog is present a the start of a map. No more cheating here
* several unit sprites got some pixel errors fixed. Big thx to Everglass for his work here.
* fixed a problem which showed some pixel of the next frame on the left border of an image. This was mainly noticeable during dialogs and there for the CO-face. The fix effects everything that gets rendered so less weird pixels for you.
* fixed a problem with the console showing the text inserted not fully when having a large log history.
* fixed a crash happening when hovering a map which was won with a co not available right cause the mod has been disabled
* fixed that the chat disappears after a certain amount of messages
* fixed a very rare case in which the savegame didn't contain the complete state of the last performed action (when saving while an action is running.)
* fixed several offset errors in battleanimations. --> They still need some work but every release we get better here. :)
* and probably a lot more which i forgot to mention

## Other
* improved debug outputs in case of crashes
* improved audio handling / music engine creation
* improved / fixed several parts of the memory management of CoW. Game runs now even more stable when before and if it crashes it's less random.
* a functional test version of an ui generator based on a xml is available. check it out in the resource folder under ui. If you want to add some additional ui items

# Beta 18

Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_18_1

This is the major update list for the release some things may have sneaked through it....

## Changes in Hotfix 0.18.1
* fixes in the second version of this hotfix
    * fixed a crash during the ai-turns when trying to resupply with an apc and more than 4 units need resupply.
    * A crash when opening some wiki/victory infos while fog of war was on -> -1 is not a valid array index, 
    * The movement animation not showing up if the upper left corner of the map wasn't visible. Ninja units
    * Building sprites for victory info not showing up. Some weird loading code here.
    * Several co's had a buggy copy & paste error lines for the ai getting which units should be build preferred for a co.
* added wiki to ingame plays under info
* map name in selection is always finished with the player count now
* amount of players is also part of the map description now
* added option to change the capture aniamtion speed seperatly
* added option to remove items from shop
* added option get all items of a given group
* remaining shop points now get updated after purchasing an item
* fixed loosing a map no longer grants shop points. --> This is a bug. And i here you whinning already.
* fixed a bug which selected co's not bought when using random co selection
* fixed captured building rendering during fog of war
* fixed units not beeing hidden completly with sonja's hidden hp feature


## Features
* added an option to disable the second co for a game in the game rules
* added co style beeing based on the player selecting the co for multiplayer games. Random CO's are always selected by the host though.
    * also added option to change the style via scripts
* user request changed player score and description order
* made auto focusing on selectable map fields for a terrain. Default no map centering will happen
* sandstorm now got it's weather change sound. Thx chopper385
* improved layout for rule selection should be a lot more structured now and easier to find the rule you want to modify
* improved battleanimations now the units don't fire at once anymore.
    * for mods with units and battle animations for them. You need to increase the time required for firing impacting etc. else parts of the battleanimation get cut off. Checkout some of the vanilla units to get an idea
* dying units in the battle animation now fade out if they don't have a special dying animation making the animations look cooler
* air untis now move a little bit up and down in battleanimations making them look more realistic
* sound volume can now be changed ingame instead of only in the option menu
* added a shop for unlocking and buying item's like co's, skins, maps campaigns etc.! If you want to unlock everything just visit the https://github.com/Robosturm/Commander_Wars/wiki/F.A.Q page.
* The way luck was used in the ACTION_FIRE always made me mad. So i took this to change and fix it.
Luck is part of the Weapon's damage calculation formula as it should always have been and is given from the ACTION_FIRE. People who modded said action please update your mod accordingly. I made sure an old modded version will still work but the luck may get calculated wrong compared to the new version.
* Tagpowers are boring in CoW right now! Well now they can be modded to have the same impacts as a perk or a CO depending on where you go with it. On top the default CoW-Tagpower now grants a +2 movement point bonus when used. So you have a benefit now compared to popping both scop's individually.
* numeric up downs now only check the input once it's done instead while inserting. This allows easier entering of values.
* all backrgrounds for the menu's are now individually moddable and some backgrounds got changed.
* added option to generate units on random maps at random positions.
* added some callbacks to give the ai some hints which units it should build prefered cause the co can use them better and which unit to be used for as a co unit. This also allows to make the ai tend to build more units of given type so it's a more unique play style to play against it. --> You should see an increased amount of direct units for max and an increased amount of indirects for grit. The numbers in the scripts are just a feeling of me how they should be.
If you find better values for a co. Feel free to send them to me.
* added tooltips to placable editor icons
* victory quotes are now a label instead of a textbox. So you get a tooltip showing the full quote. while Quotes longer than the given space are cut off at those positions.
* normal ai now uses units with resupply actions a bit better. 
* added support for multiplayer games to have different mods active as long as they're marked pure cosmetic. Default disabled. Be warned if the mods are wrongly claimed cosmetic -> You can get a crash or an unplayable game state during your multiplayer session
* power animation texts may use a smaller font if the screen is to small

## Modding
* added option to make a weapon a pure direct or indirect weapon independend of the unit's firerange. Also added an option to further modify when a unit can attack with a given weapon. Checkout unit.js and ACTION_FIRE.js
* added some modified options for loading unit sprites. You can reset sprites using resetSprites() and loadSprites got an optional argument preventing the sprites gettting flipped based on the palyer they get loaded for.
* added modding callback when the zoom level of the map changes.
* added support for mods to be dependend on other mods and added options to show if a mod is compatible or incompatible with other mods. This also makes them selectable or not in the option menu.
* added callback setCoRangeEnabled which can be called during the activatePower functions to enable the Drawing of the CO-Range. The flag is toggled via the game during startOfTurn and when activating a power. However you can overwrite this behaviour in said callback
* added callback for postAction for co's, perks and tagpower
* extended game script actionDone and unit postAction callback to contain the action performed
* added pure cosmetic flag to mod description file

## Bug Fixes
* fixed co power use counter not working correctly
* fixed ai using a couple of actions that couldn't be used in certain scenarios when modded
* fixed a crash when clicking on the arrow's of sliders to fast. Stop clicking you idiots. :D
* hunted down a bug which didn't update values correctly when changing the value of a slider via the spinbox
* fixed a bug when trying to skip dialigs or cutscenes during enemy phases
* fixed a bug with destroyed tiles changing surrounding tiles removing certain terrain parts. --> For mods replace the calls in onDestroyed replaceTerrain with replaceTerrainOnly
* fixed movements over mine building for hovercrafts
* fixed replay freezings when seeking or stop/playing
* fixed a crash when winning a map more than 5 times
* fixed game freezing when skipping the start of turn animation or cop/scop animations during an ai's turn
* fixed transport unit icons beeing alway os army units in orange. They're not everywhere any more
* fixed rare race condition between timer and sprite creation leading to tooltip text getting stuck on screen

# Beta 17

Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_17

## Features
* Improved overall performance of the game -> you should mainly realize that in the map editor or multiturn paths on larger maps
* Improved flare usage for ai
* improved ui focus and defocus behaviour. It should be way easier to use the ui now.
* improved ai behvaiour for stucked units
* improved/ added option to configure auto camera focusing at the start of a human turn
* added option to disable ingame map coordinates
* added recording of best scores for each map
* improved rendering
* added AW1-CO-Styles to the game
* added key option to take ingame screenshots
* refactored ingame gui layout for unit and terrain info. The new layout should give a better way to understand all information given.
* added option to modify gamma and brightness of the game
* option to show progress to certain victory rules while playing the game
* improved map scrolling
* nerfed adam
* added the war room to the game. --> currently the AW 2 war room maps are included
* added a new vanilla mod which removes the limitations where a unit or terrain can be placed in the editor.

## Modding
* added option to modify most constants used by the ai so you can change how and what the ai does.
* added onCapture callback for buildings
* added getOffensiveFieldBonus and getDeffensiveFieldBonus for terrains and buildings granting another layer for custom terrains
* added startOfTurn function to terrains giving you the chance to make fire emblem like mines or other stuff

## Bugs
* fixed minimap
* fixed weather forecast for loaded multiplayers
* fixed a bug leading to a power bar loose when joining a co unit
* fixed ai usage of flares doing illegal moves
* fixed some rendering issues
* fixed/changed how bannlists are loaded if they were never touched in a map --> only applies to newly saved maps.
* fixed IK-486-B7's co-zone no works as intended

## Behind the scences
With the latest release a lot of stuff has been added which always results in more or less dirty code.
So i took my time to cleanup a lot of the mess i produced the result is an overall more responsive game.
And also gurantees the game can be developed and improved in the future without getting a headache.

# Beta 16

Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_16

## Features
* improved ai speed
* ai now uses flares
* added patrol ai stance for map editor units
* added gamerule to enable/disable resupply of material via apc's/buildings etc. 
   -> Disabled by default
   -> removed disabled resupply material from aw dc unit mod. -> Set it up via the rules instead
* added achievement system and achievements. (and yes you can mod in new ones)
    * take a look here for modding: https://github.com/Robosturm/Commander_Wars/wiki/Modding-Achievementsystem
* added keys for navigating in the editor selection panel
* improved how jumping to next unit/building works.
* new icons for some ingame menus -> Thx DerpyKong
* improved several ui parts.

## Bug Fixes
* fixed transfer unit mod
* fixed co beast
* fixed resetting of ammo when loading a savegame
* fixed andy's and caulder co description
* fixed ai can stay on teleport tiles with transport units
* fixed some ai cheating mechanism and improved silo usage of the ai
* fixed some ui crashes and fixed some ui bugs
* fixed power charging with charge rates smaller 1
* fixed select all button for perk bann list
* fixed aw dc weather mod now reduces the max movement points by 1 instead of increasing movement costs per terrain
* fixed rare crashes caused by bad oxygine intrusive_pointer design

# Beta 15

Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_15

## Features
* added an auto camera following while ai/other network players performs actions
* improved and loading speed and removed loading screen during map selection
* updated mine sprites to look aw dc like. Thx to ballin for that
* added facial expression to a couple of aw dc co's. Thx to chopper 385 for that.
* optimized unit and terrain sorting for pages and the editor. As well as added option to mod the soorting order
* initial version for hosting a dedicated server
* added option to select generic scripts for a map during rule selection for a map
* improved rendering to further reduce/remove pixel errors
* support for a secondary key assignement.
* new vanilla mod for negativ perks
* option for selection the army of a player
--> for modding provide an image named icon_ + Army name in the images/game folder of your mode and extend the PLAYER.armies array. :)
* and a lot more i guess

## Modding
* added option to do startOfTurn stuff for a player
* added option to make standng unit aniamtions for different armies more cross mod compatible check out infantry.js files etc.
* added option to mod when a trap gets activated. Checkout the action trap for more details
* added option to mod in base terrain scaling (may not work for all positions yet)
* increased modding options for co's
* improved modding options for building lists over multiple mods
* added support for inserting values in description texts  so the implementation and the description are consistent. See Kanbei, Colin etc. for an example.

## Bug Fixes
* AW-Terrain Image mod hotfix is part of the normal release
* Joey First-Strike COP works again as intended
* fixed counter attacks against stealth bombers while stealthed
* fixed ozzy and adam counter damage/defense calculations
* fixed metal army submarine sprite
* fixed a bugh which leads to attackers dealing damage as if they have 1HP less in certain scenarios.
* fixed closed player ai doesn't work as intended
* fixed grits debuff to be applied to all direct units except infantry
* fixed csv weapon importer column custom for mods 
* fixed some co-zone buffs not showing up in the wiki for some co's like jake, olaf etc.
* fixed clients beeing able to swap co's when continuing a savegame
* fixed robo-andy activating healing and damaging ability at the same attack.
* several minor typo fixes

## Other stuff
* added support for a linux build. Thx to Koi-Koi here.

# Beta 14

Get it here: https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_14

## Features
* attacker log no shows question marks for attack position. If the player couldn't see the tile during the attack
* attack log und unit info now show buildings beneath units
* reworked which buildings and counts are shown during map preview. Buildings not on the map are now not shown.
* added option to select how the ingame co info is shown right/left or flipping
* Neotanks, Heavy/Medium Tanks, Recons, Light Tanks, Mech have a complete battleanimtion set for moving in stopping and attacking air, ground units or infantries on mountains. 👍 
* added option to save a campaign and load a campaign outside of a map
* added option to modify power bar chargerate
* added new bannlist to bann actions and perks
* added a couple of new events for scripting
    * change owner of units and buildings
    * change team of a player
    * spawn a building
    * center the map on a given tile
    * play a sound
* added a new mod which allows players to transfer a unit to an ally player. The action will only be used by human players
* tuned down how much indirects the ai builds
* added cross marker for ai attacks
* improved graphics for co's. Thx for that chopper385
* updated aw2-terrain image mod to support desert and snow tiles. Thx for that laxative
* improved overworld unit spruites. Thx for that Everglass
* new mod bringing back an 10 year old Commander Wars idea. The weapon triangle for a couple of units of the same price. Mainly making sea and air battles more interesting since the dominant unit of each type gets a unit which counters it.
* new teal isles co walter
    * added option to make perks and co's with perfect hp vision (allowing you to see the exact hp of a unit) This is still countered by sonja's hp hidding skills
* new mode for changing the unit icons for hp ammo etc to original aw style. Thx for the work Clockmaster Blitzkrieg

# Modding
* added option for unselectable perks to perk scripts
* added option for modding in custom unit types in addition to the existing tank, infantry etc.
* reworked how army dependend sprites are selected
    * you may stay with the current implentation or upgrade to the new one. Using the new one makes it easier to make compatible mods.
if you wanna upgrade simply remove the old implementation and add a line like this similar to how tagpowers are extended.
First value is the short string of the army and second is the short army string used in the sprite name.:
    
    INFANTRY.push(["dt", "dt"]);
* added option to mod in your own game rules to enable/disable certain stuff coming with your mod for a single map. Take a look at: https://github.com/Robosturm/Commander_Wars/wiki/Modding

## Bug Fix
* Fixed saving a map scripts previous loaded from a map script in the editor
* fixed scaling of submarine sprites
* fixed recon damage against anti-tanks
* added hotfix for old graphic cards rendering as default
* fixed random co's not beeing the same in multiplayer games
* fixed not saving and loading of the window position of CoW. Now the Window pops up at the last used position when closing the game.
* fixed some crashes when ending a game
* fixed a crash when using immdeiate start in script editor for maps not using a campaign
* fixed script event capture building for neutral buildings
* improved selection for in area events avoiding to configure it in a way which leads to a none working script
* fixed joining onto a co unit is now possible
* fixed a bug with maximum shown co player infos
* fixed a bug which causes crashes when images aren't found
* fixed amy's defense boost not getting applied correctly at the borders of her co-zone.
* fixed alexanders cop never worked. The implementation was hiding.
* fixed a multiplayer bug causing asynchron games due to having different game speeds on host and client side.
* fixed a crash when importing maps from aw bw
* fixed a rare bug causing to select the wrong weapon for units.
* fixed possible crashes for empty menus
* fixed a couple of texts
* fixed ai attacking neutral terrain in multiplayer after reloading a savegame
* added missing map Great Sea Battle
* fixed several typos in the CO-Descriptions. Thx Danmark for your work here. :)
* fixed a bug causing certain perks to be applied for all players instead of the choosen co.
* fixed a bug which makes aw campasign maps unplayable with turn or building limits.
* fixed transferring maps and scripts in multiplayer games
* fixed  wrongly shown co face in game for power and funds sidebar

# Beta 13

Released get it here https://github.com/Robosturm/Commander_Wars/releases/tag/Beta_13

## Features
* reworked layout for attack log
* added army value to game info
* added hp of a unit to unit info
* updated terrain and unit selection view in the map editor. They have no sections seperating units and terrains after their type.
* added a mod to change the damage formula to aw 2/ds style.
* added a mod to change the co system to that of advance wars darc conflict
* added a quick selection option to select your prefered advance wars game style in the mod options.
* option for random co selection to make each co unique
* improved ai building order greater indirect to direct ratio and less spam of hovercrafts
* added options for colortables so now you can play with the original AW-Colors for overworld units
    * see https://github.com/Robosturm/Commander_Wars/wiki/Commander-Wars-Image-Recoloring for more details, if you want to apply the changes to your mod
* added option to auto save the game. Take a look at the optionmenu
* added flipping of the CO-Info based on the cursor position
* added option for selecting the max amount of co's shown on the side during a game play
* added option to show fire of units in range of the current selected unit
* higly improved generating speed of random maps
* added option for improved rendering
* seperated walking animation speed into a seperate value
* added option for auto saving games in a fixed time cycle
* added loading screen to random map generation and maybe other things that take some time.
* added Advance Wars like HQ Victory Rule
* improved opengl rendering
* bases can now supply units based on unit types rather than only the construction list allowing them to refill units not producable by the co. E.g Waterplanes get refilled and repaired by airports and temp airports.
* smoothed map selection and map loading
* added firerange cursor for indirect units
* added aw dc and aw ds weather mod

## Modding
* you may look at your mod and updating the unit and building sprite
* made power gain more easy to mod
    * This requires mods modifying the ACTION_FIRE to update the gainPowerStar -Part check out the base script for that
* Capture animations need to be reworked if you use them in your mod.
* reworked how co's get weather immnunity check out the new function for co's and perks
* For Powers and Superpowers of CO's the following three lines can be removed from the activate function. The game now automatically starts the power theme of the co instead.

        audio.clearPlayList();
        CO_VARLOT.loadCOMusic(co);
        audio.playRandom();

## Bug Fixes
* Com Defender now has the correct name instead of Com Attacker
* fixed perks giving you a lot of power gain/ reducing the power meter more on co unit lost. Whoops.
* fixed loading of certain savegames and maps
* fixed loading of certain wikipage icons
* fixed loading of custom wikipages which overwrite existing pages
* fixed multiturn planning leading to async games in multiplayer and crashes in replays
* fixed two major bugs which lead to asynchron multiplayer games, due to generating wrong random numbers
* fixed a bug which made CO Music play from the looping point instead of the start when starting to play a CO-Music. Now it starts at the starts and continues at the looping point.
* fixed some damage weapons in aw/ds and dc mods not loading
* fixed snow debuf isn't applied on air units moving over roads etc.
* fixed co styles for jess and hachi not showing up. They're now selectable. Sneaky, sneaky
* fixed buildings having more than 100 HP but not beeing visible in the game.
* fixed mouse cursor not hovering the first item when opening an ingame menu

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

## Multiplayer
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


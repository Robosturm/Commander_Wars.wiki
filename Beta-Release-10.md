# Features
* added option for multiple configurations for victory conditions
    * Elimination can either be selected for single player or as team. Removed the restriction of counter attacks
    * Capture Victory can either be selected for single player or as team.
    * Turn Limit adds the option to select the victory team after the time is up.

# Modding
* Units got postAction callback gets called after an action for this unit has been performed. This allows you to create units which autohide in forest or similar stuff.
* Units getBonusOffensive callback. Here you can modify the attack boost for a unit based on position or defender etc. Similar to the CO callback.
* Units getBonusDefensivecallback. Here you can modify the defence boost for a unit based on position or attcker etc. Similar to the CO callback.
* Units postBattleActions callback. Here you can do unit specific things after a unit attacked or got attacked based on damage or the defender/attacker stats.
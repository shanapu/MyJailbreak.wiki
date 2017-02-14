This plugins open a Gunmenu to players. Terrorists only on EventDays.  

**Commands**

```
sm_weapon - Open the weapon menu if enabled (in EventDays/for CT)
```
set your own custom command. take a look at "sm_weapons_cmds"


**ConVars**

```
// 0 - disabled, 1 - enable g_hWeapons menu - you shouldn't touch these, cause events days will handle them
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_enable "1"

// Set your custom chat command for weapon menu(!weapon (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
// -
// Default: "gun, guns, g_hWeapons, gunmenu, weaponmenu, giveweapon, arms"
sm_weapons_cmds "gun, guns, g_hWeapons, gunmenu, weaponmenu, giveweapon, arms"

// 0 - disabled, 1 - enable g_hWeapons menu for T - you shouldn't touch these, cause events days will handle them
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_t "0"

// 0 - disabled, 1 - enable g_hWeapons menu for CT - you shouldn't touch these, cause events days will handle them
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_ct "1"

// 0 - disabled, 1 -  enable autoopen weapon menu on spawn
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_spawnmenu "1"

// 0 - disabled, 1 - enable AWP in menu
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_awp "1"

// 0 - disabled, 1 - enable scar20 & g3sg1 in menu
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_autosniper "1"

// 0 - disabled, 1 - enable negev in menu
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_negev "1"

// 0 - disabled, 1 - enable m249 in menu
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_m249 "1"

// 0 - disabled, 1 - warden get a g_bTA grenade with g_hWeapons - need MyJB warden
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_warden_tagrenade "1"

// 0 - disabled, 1 - warden get a healthshot with g_hWeapons - need MyJB warden
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_warden_healthshot "1"

// 0 - disabled, 1 - CT get Kevlar & helm on Spawn
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_kevlar "1"

// 0 - remove all armor on eventdays, 1 - give all player armor on eventdays
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_kevlar_eventdays "1"

// 0 - disabled, 1 - enable autoopen the MyJailbreak !menu after weapon given.
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_weapons_jbmenu "1"
```

![](http://shanapu.de/myjb/weapons.jpg)


**Files**

> /addons/sourcemod/plugins/MyJailbreak/weapons.smx  
> /addons/sourcemod/scripting/MyJailbreak/weapons.sp  
> /addons/sourcemod/translation/MyJailbreak.Weapons.phrases.txt  

This plugins allows players to open a menu with ","-Key (buyammo) or command.   
It will show different menus for Terrorists, Counter-Terrorists, admin & warden. The menu shows only features that are enabled (e.g at EventDays no warden menu).
  
**Commands**

```
sm_menu - opens the menu depends on players team/rank
sm_eventdays - open a vote EventDays menu for player
sm_setdays - open a set EventDays menu for warden or admins
sm_voteday - opens/start the vote a eventday menu for all player
 
set your own custom command. take a look at "sm_menu_cmds_***"
```

**ConVars**

```
sm_menu_version - Shows the version of the SourceMod plugin MyJailbreak - Menu
sm_menu_enable: 0 - disabled, 1 - enable Jailbreak menu
sm_menu_cmd: Set your custom chat command for Last Guard Rule. no need for sm_ or !. Default "panel" results in !panel /panel & sm_panel
sm_menu_ct: 0 - disabled, 1 - enable Jailbreak menu for CT
sm_menu_t: 0 - disabled, 1 - enable Jailbreak menu for Terrorists
sm_menu_warden: disabled, 1 - enable Jailbreak menu for warden
sm_menu_days: 0 - disabled, 1 - enable vote/set EventDays menu
sm_menu_close: 0 - disabled, 1 - close menu after action
sm_menu_start: 0 - disabled, 1 - open menu on every roundstart
sm_menu_team: 0 - disabled, 1 - enable join team on menu
sm_menu_flag - Set flag for admin/vip to start a voting & see admin menus. Default "g"
sm_menu_voteday_warden - 0 - disabled, 1 - allow warden to start a voting
sm_menu_voteday_admin - 0 - disabled, 1 - allow admin/vip  to start a voting
sm_menu_voteday_cooldown_day" - Rounds cooldown after a voting until voting can be start again
sm_menu_voteday_cooldown_start - Rounds until voting can be start after mapchange.

sm_menu_cmds_menu - Set your custom chat command for open menu(!menu (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default panel, menus, m
sm_menu_cmds_days - Set your custom chat command for open menu(!eventdays (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default days, day, ed
sm_menu_cmds_setday - Set your custom chat command for open menu(!menu (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default sd, setdays
sm_menu_cmds_voting - Set your custom chat command for open menu(!menu (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default vd, votedays
```

**Menu Structure**

![](http://shanapu.de/myjb/menu.png)    
Warden Menu (Mute Menu missing on picture)

***WardenMenu***

* Weapon Menu
* Open Cells
* Close Cells
* Set deputy
* Countdown
    *    Beginn a Start Countdown
    *    Beginn a Stop Countdown
    *    Set a Start/Stop Countdown
        *    15 seconds
        *    30 seconds
        *    45 seconds
        *    1 Minute
        *    1 Minute 30 seconds
        *    2 Minutes
        *    3 Minutes
        *    5 Minutes
* Count nearby prisoner
* Give player freeday
* Mark/Unmark rebel
* TeamGames Menu (if installed)
* TeamGames Games (if installed)
* Math Quiz
* Start Event Day Voting
* Set a Event Days
    *    War
    *    FFA
    *    Zombie
    *    Hide
    *    Catch & Freeze
    *    Suicide Bomber
    *    HEbattle
    *    NoScope
    *    DuckHunt
    *    Drunken
    *    Zeus
    *    Knifefight
    *    TorchRelay
    *    Cowboy
    *    Freeday
* Toggle Bullet sparks
* Painter Menu
    *    Enable Painter for terrors
    *    Disable Painter
    *    Rainbow
    *    White
    *    Red
    *    Green
    *    Blue
    *    Yellow
    *    Cyan
    *    Magenta
    *    Orange
* Laser Pointer Menu
    *    Rainbow
    *    White
    *    Red
    *    Green
    *    Blue
    *    Yellow
    *    Cyan
    *    Magenta
    *    Orange
* Extend round time
* Mute Menu
    *    Mute a Terrorists
    *    Unute a Terrorists
* Checkplayer
* Toggle Friendly Fire
* Toggle No Block
* Kill a random Player
    *    Are you sure?
        *    Yes
        *    No
* Leave warden
* Rules


***DeputyMenu***

* Weapon Menu
* Open Cells
* Close Cells
* Countdown
    *    Beginn a Start Countdown
    *    Beginn a Stop Countdown
    *    Set a Start/Stop Countdown
        *    15 seconds
        *    30 seconds
        *    45 seconds
        *    1 Minute
        *    1 Minute 30 seconds
        *    2 Minutes
        *    3 Minutes
        *    5 Minutes
* Count nearby prisoner
* Give player freeday
* Mark/Unmark rebel
* TeamGames Menu (if installed)
* TeamGames Games (if installed)
* Math Quiz
* Toggle Bullet sparks
* Painter Menu
    *    Enable Painter for terrors
    *    Disable Painter
    *    Rainbow
    *    White
    *    Red
    *    Green
    *    Blue
    *    Yellow
    *    Cyan
    *    Magenta
    *    Orange
* Laser Pointer Menu
    *    Rainbow
    *    White
    *    Red
    *    Green
    *    Blue
    *    Yellow
    *    Cyan
    *    Magenta
    *    Orange
* Extend round time
* Mute Menu
    *    Mute a Terrorists
    *    Unute a Terrorists
* Checkplayer
* Toggle Friendly Fire
* Toggle No Block
* Kill a random Player
    *    Are you sure?
        *    Yes
        *    No
* Leave deputy
* Rules


***Counter-Terrorists Menu***

* Weapon Menu
* Become warden
* Vote for Event Days
    *    War
    *    FFA
    *    Zombie
    *    Hide
    *    Catch & Freeze
    *    Suicide Bomber
    *    HEbattle
    *    NoScope
    *    DuckHunt
    *    Drunken
    *    Zeus
    *    Knifefight
    *    TorchRelay
    *    Cowboy
    *    Freeday
* Checkplayer
* Join Terrorists
    *    Are you sure?
        *    Yes
        *    No
* Rules


***Terrorists Menu***

* Weapon Menu
* Request Menu
    *    Report Freekill
    *    Repeat announcement
    *    Refuse a game
    *    Request Healing
    *    Capitulation
* Vote against warden
* Vote for Event Days
    *    War
    *    FFA
    *    Zombie
    *    Hide
    *    Catch & Freeze
    *    Suicide Bomber
    *    HEbattle
    *    NoScope
    *    DuckHunt
    *    Drunken
    *    Zeus
    *    Knifefight
    *    TorchRelay
    *    Cowboy
    *    Freeday
* Join CT queue (!guard)
or
* Join Counter-Terrorists
    *    Are you sure?
        *    Yes
        *    No
* Rules


***Additionally for Admins***

* Start Event Day Voting
* Set a Event Days
    *    War
    *    FFA
    *    Zombie
    *    Hide
    *    Catch & Freeze
    *    Suicide Bomber
    *    HEbattle
    *    NoScope
    *    DuckHunt
    *    Drunken
    *    Zeus
    *    Knifefight
    *    TorchRelay
    *    Cowboy
    *    Freeday
* Remove warden
* Set new warden
    *    Choose Player
        *    sure kick old warden?
        *    Yes
        *    No
* Admin menu


![](http://shanapu.de/myjb/menu.png)

**Files**

> /addons/sourcemod/plugins/MyJailbreak/menu.smx  
> /addons/sourcemod/scripting/MyJailbreak/menu.sp  
> /addons/sourcemod/translation/MyJailbreak.Menu.phrases.txt  
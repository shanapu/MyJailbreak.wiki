This plugin allows players to vote and warden or admin to start this or next round the event day freeday.  
Auto Freeday on first round after mapstart (Default).
On Round start cells open for freeday and enabled damage (Default).

**Commands**

```
sm_freeday - Allows players to vote for a freeday 
sm_setfreeday - Allows the Admin or warden to set freeday as next round
  
set your own custom command. take a look at "sm_freeday_cmds_***"
```

**ConVars**

```
// 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_enable "1"

// Set your custom chat command for Event voting(!freeday (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
// -
// Default: "fd, free"
sm_freeday_cmds_vote "fd, free"

// Set your custom chat command for set Event(!setfreeday (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
// -
// Default: "sfreeday, sfd"
sm_freeday_cmds_set "sfreeday, sfd"

// 0 - disabled, 1 - allow warden to set freeday round
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_warden "1"

// 0 - disabled, 1 - allow admin/vip to set freeday round
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_admin "1"

// Set flag for admin/vip to set this Event Day.
// -
// Default: "g"
sm_freeday_flag "g"

// 0 - disabled, 1 - allow player to vote for freeday
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_vote "1"

// When admin set event (!setfreeday) = 0 - start event next round, 1 - start event current round
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_begin_admin "1"

// When warden set event (!setfreeday) = 0 - start event next round, 1 - start event current round
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_begin_warden "1"

// When users vote for event (!freeday) = 0 - start event next round, 1 - start event current round
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_begin_vote "0"

// When warden/admin start eventday voting (!sm_voteday) and event wins = 0 - start event next round, 1 - start event current round
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_begin_daysvote "0"

// 0 - disabled, 1 - auto freeday when there is no CT
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_noct "1"

// 0 - warden disabled, 1 - allow player to become warden
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_allow_warden "0"

// 1 - respawn on NoCT Freeday / 2 - respawn on firstround/vote/set Freeday / 3 - Both
// -
// Default: "1"
// Minimum: "1.000000"
// Maximum: "3.000000"
sm_freeday_respawn "1"

// Time in seconds player will respawn after round begin
// -
// Default: "120"
// Minimum: "1.000000"
sm_freeday_respawn_time "120"

// 0 - disabled, 1 - auto freeday first round after mapstart
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_firstround "0"

// 0 - disabled, 1 - enable damage on freedays
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_damage "1"

// Round time in minutes for a single freeday round
// -
// Default: "5"
// Minimum: "1.000000"
sm_freeday_roundtime "5"

// Rounds until freeday can be started again.
// -
// Default: "0"
// Minimum: "0.000000"
sm_freeday_cooldown_day "0"

// 0 - disabled, 1 - ignore the cooldown when admin/vip set freeday round
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_freeday_cooldown_admin "1"
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/freeday.smx  
> /addons/sourcemod/scripting/MyJailbreak/freeday.sp  
> /addons/sourcemod/translation/MyJailbreak.FreeDay.phrases.txt  
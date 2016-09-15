This plugin allows players to vote and warden to set next round to freeday.  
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
sm_freeday_version - Shows the version of the SourceMod plugin MyJailbreak - freeday
sm_freeday_enable: 0 - disabled, 1 - enable the freeday plugin. Default 1
sm_freeday_setw: 0 - disabled, 1 - allow warden to set next round freeday. Default 1
sm_freeday_seta: 0 - disabled, 1 - allow Admin to set next round freeday round. Default 1
sm_freeday_flag: Set flag for admin/vip to set this Event Day. Default g
sm_freeday_vote: 0 - disabled, 1 - allow player to vote for freeday. Default 1
sm_freeday_noct: 0 - disabled, 1 - auto freeday when there is no CT. Default 1
sm_freeday_respawn - 1 - respawn on AutoFreeday when no CTs / 2 - respawn on firstround/vote/set Freeday / 3 - Both
sm_freeday_respawn_time - Time in seconds the player will respawn after round begin. Default 120
sm_freeday_roundtime - Roundtime for a single freeday round in minutes (not on sm_freeday_noct). Default 5
sm_freeday_firstround - auto freeday first round after mapstart. Default 1
sm_freeday_damage: 0 - disabled, 1 - enable damage on freedays. Default 1
sm_freeday_cooldown_day - Rounds until event can be started again. Default 0

sm_freeday_cmds_vote - Set your custom chat command for Event voting(!freeday (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default fd, free
sm_freeday_cmds_set - Set your custom chat command for set Event(!setfreeday (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default sfreeday, sfd
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/freeday.smx  
> /addons/sourcemod/scripting/MyJailbreak/freeday.sp  
> /addons/sourcemod/translation/MyJailbreak.FreeDay.phrases.txt  
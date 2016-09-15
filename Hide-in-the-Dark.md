This plugin allows players to vote and warden to set next round to hide in the dark.  
Map is darken. CTs freezed, Cells open and Ts got time to hide on map. CT got a TA Grenade & more movement speed.  
When CT unfreezed (30sec. default) Ts get freezed (default).  

**Commands**

```
sm_hide - Allows players to vote for a hide
sm_sethide - Allows the Admin or warden to set hide as next round
```
set your own custom command. take a look at "sm_hide_cmds_***"


**ConVars**

```
sm_hide_version - Shows the version of the SourceMod plugin MyJailbreak - hide
sm_hide_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
sm_hide_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
sm_hide_flag: Set flag for admin/vip to set this Event Day. Default g
sm_hide_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
sm_hide_enable: 0 - disabled, 1 - enable the hide plugin. Default 1
sm_hide_rounds: Rounds to play in a row
sm_hide_roundtime - Roundtime for a single hide round in minutes. Default 5
sm_hide_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_hide_hidetime - Time in seconds to hide. Default 30
sm_hide_freezehider: 0 - disabled, 1 - enable freeze hider when hidetime gone. Default 1
sm_hide_tagrenades: how many tagrenades a guard have? Default 3
sm_hide_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_hide_cooldown_day - Rounds until event can be started again. Default 3
sm_hide_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set hide round
sm_hide_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_hide_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"
sm_hide_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_hide_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"

sm_hide_cmds_vote - Set your custom chat command for Event voting(!hide (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
sm_hide_cmds_set - Set your custom chat command for set Event(!hide (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/hide.smx  
> /addons/sourcemod/scripting/MyJailbreak/hide.sp  
> /addons/sourcemod/translation/MyJailbreak.Hide.phrases.txt  
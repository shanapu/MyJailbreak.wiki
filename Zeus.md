
This plugin allows players to vote and warden to set next round to zeus.  
On Round start cells open everybody got a zeus & knife. On kill you get a new zeus. Nodamage time (def. 30sec).

**Commands**

```
sm_zeus - Allows players to vote for a zeus round
sm_setzeus - Allows the Admin or warden to set zeus as next round
```
set your own custom command. take a look at "sm_zeus_cmds_***"


**ConVars**

```
sm_zeus_version - Shows the version of the SourceMod plugin MyJailbreak - zeus
sm_zeus_enable: 0 - disabled, 1 - enable the zeus plugin. Default 1
sm_zeus_setw: 0 - disabled, 1 - allow warden to set next round zeus. Default 1
sm_zeus_seta: 0 - disabled, 1 - allow Admin to set next round zeus round. Default 1
sm_zeus_flag: Set flag for admin/vip to set this Event Day. Default g
sm_zeus_vote: 0 - disabled, 1 - allow player to vote for zeus. Default 1
sm_zeus_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_zeus_rounds: Rounds to play in a row
sm_zeus_allow_lr - enable, Last Request on last round
sm_zeus_roundtime - Roundtime for a single zeus round in minutes. Default 5
sm_zeus_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_zeus_trucetime - Time in seconds damage is disbaled. Default 15
sm_zeus_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_zeus_cooldown_day - Rounds until event can be started again. Default 3
sm_zeus_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set zeus round
sm_zeus_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_zeus_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"
sm_zeus_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_zeus_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"
sm_zeus_cmds_vote - Set your custom chat command for Event voting(!zeus (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default taser
sm_zeus_cmds_set - Set your custom chat command for set Event(!setzeus (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default szeus, staser
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/zeus.smx  
> /addons/sourcemod/scripting/MyJailbreak/zeus.sp  
> /addons/sourcemod/translation/MyJailbreak.Zeus.phrases.txt  
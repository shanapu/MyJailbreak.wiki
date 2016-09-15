
This plugin allows players to vote and warden to set next rounds to noscope  
On Round start cells open everybody got sniper rifle with noscope and low gravity. Nodamage time (def. 30sec).

**Commands**

```
sm_noscope - Allows players to vote for a noscope
sm_setnoscope - Allows the Admin or warden to set noscope as next round
```
set your own custom command. take a look at "sm_noscope_cmds_***"


**ConVars**

```
sm_noscope_version - Shows the version of the SourceMod plugin MyJailbreak - noscope
sm_noscope_enable: 0 - disabled, 1 - enable the noscope plugin. Default 1
sm_noscope_setw: 0 - disabled, 1 - allow warden to set next round noscope. Default 1
sm_noscope_seta: 0 - disabled, 1 - allow Admin to set next round noscope round. Default 1
sm_noscope_flag: Set flag for admin/vip to set this Event Day. Default g
sm_noscope_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_noscope_vote: 0 - disabled, 1 - allow player to vote for noscope. Default 1
sm_noscope_rounds: Rounds to play in a row. Default 1
sm_noscope_allow_lr - enable, Last Request on last round
sm_noscope_weapon: 1 - ssg08 / 2 - awp / 3 - scar20 / 4 - g3sg1. Default 1
sm_noscope_random: 0 - disabled, 1 - get a random weapon (ssg08,awp,scar20,g3sg1) ignore: sm_noscope_weapon. Default 1
sm_noscope_gravity: 0 - disabled, 1 - enable low Gravity for noscope. Default 1
sm_noscope_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
sm_noscope_roundtime - Roundtime for a single noscope round in minutes. Default 5
sm_noscope_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_noscope_trucetime - Time in seconds damage is disbaled. Default 15
sm_noscope_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_noscope_cooldown_day - Rounds until event can be started again. Default 3
sm_noscope_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set no scope round
sm_noscope_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_noscope_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"
sm_noscope_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_noscope_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"

sm_noscope_cmds_vote - Set your custom chat command for Event voting(!noscope (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default scope, ns
sm_noscope_cmds_set - Set your custom chat command for set Event(!setnoscope (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default sscope, sns
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/noscope.smx  
> /addons/sourcemod/scripting/MyJailbreak/noscope.sp  
> /addons/sourcemod/translation/MyJailbreak.NoScope.phrases.txt  
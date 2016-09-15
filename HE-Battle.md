
This plugin allows players to vote and warden to set next round to HEbattle.  
On Round start cells open everybody got HE grenate with low gravity(Default) and reduced HP.

**Commands**

```
sm_hebattle - Allows players to vote for a hebattle
sm_sethebattle - Allows the Admin or warden to set hebattle as next round
```
set your own custom command. take a look at "sm_hebattle_cmds_***"


**ConVars**

```
sm_hebattle_version - Shows the version of the SourceMod plugin MyJailbreak - hebattle
sm_hebattle_enable: 0 - disabled, 1 - enable the hebattle plugin. Default 1
sm_hebattle_setw: 0 - disabled, 1 - allow warden to set next round HEbattle. Default 1
sm_hebattle_seta: 0 - disabled, 1 - allow Admin to set next round HEbattle round. Default 1
sm_hebattle_flag: Set flag for admin/vip to set this Event Day. Default g
sm_hebattle_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_hebattle_vote: 0 - disabled, 1 - allow player to vote for HEbattle. Default 1
sm_hebattle_hp: HP a Player get on Spawn. Default 85
sm_hebattle_rounds: Rounds to play in a row
sm_hebattle_allow_lr - enable, Last Request on last round
sm_hebattle_gravity: 0 - disabled, 1 - enable low Gravity for hebattle. Default 1
sm_hebattle_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
sm_hebattle_roundtime - Roundtime for a single hebattle round in minutes. Default 5
sm_hebattle_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_hebattle_trucetime - Time in seconds damage is disbaled. Default 15
sm_hebattle_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_hebattle_cooldown_day - Rounds until event can be started again. Default 3
sm_hebattle_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set hebattle round
sm_hebattle_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_hebattle_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"
sm_hebattle_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_hebattle_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"

sm_hebattle__cmds_vote: Set your custom chat command for Event voting(!hebattle_ (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default he, heb
sm_hebattle__cmds_set: Set your custom chat command for set Event(!sethebattle_ (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default shebattle, she
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/hebattle.smx  
> /addons/sourcemod/scripting/MyJailbreak/hebattle.sp  
> /addons/sourcemod/translation/MyJailbreak.HEbattle.phrases.txt  

This plugin allows players to vote and warden to set next round to knifefight.  
On Round start cells open everybody KnifeOnly with thirdperson, low gravity(Default), Iceskates and reduced HP(Default).

**Commands**

```
sm_knifefight - Allows players to vote for a knifefight 
sm_setknifefight - Allows the Admin or warden to set knifefight as next round
```
set your own custom command. take a look at "sm_knifefight_cmd"


**ConVars**

```
sm_knifefight_version - Shows the version of the SourceMod plugin MyJailbreak - knifefight
sm_knifefight_enable: 0 - disabled, 1 - enable the knifefight plugin. Default 1
sm_knifefight_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "knife" results in !knife /knife & sm_knife
sm_knifefight_setw: 0 - disabled, 1 - allow warden to set next round knifefight. Default 1
sm_knifefight_seta: 0 - disabled, 1 - allow Admin to set next round knifefight round. Default 1
sm_knifefight_flag: Set flag for admin/vip to set this Event Day. Default g
sm_knifefight_vote: 0 - disabled, 1 - allow player to vote for knifefight. Default 1
sm_knifefight_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_knifefight_thirdperson: 0 - disabled, 1 - enable thirdperson for knifefight. Default 1
sm_knifefight_rounds: Rounds to play in a row
sm_knifefight_allow_lr - enable, Last Request on last round
sm_knifefight_gravity: 0 - disabled, 1 - enable low Gravity for knifefight. Default 1
sm_knifefight_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
sm_knifefight_iceskate: 0 - disabled, 1 - enable iceskate for knifefight. Default 1
sm_knifefight_iceskate_value - Ratio iceskate (5.2 normal). Default 0.8
sm_knifefight_roundtime - Roundtime for a single knifefight round in minutes. Default 5
sm_knifefight_trucetime - Time in seconds damage is disbaled. Default 15
sm_knifefight_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_knifefight_cooldown_day - Rounds until event can be started again. Default 3
sm_knifefight_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_knifefight_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"
sm_knifefight_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_knifefight_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/knifefight.smx  
> /addons/sourcemod/scripting/MyJailbreak/knifefight.sp  
> /addons/sourcemod/translation/MyJailbreak.KnifeFight.phrases.txt  
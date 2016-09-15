This plugin allows players to vote and warden to set next rounds to cowboy  
On Round start cells open everybody got revolver or dual barettas. Nodamage time (def. 30sec).

**Commands**

```
sm_cowboy - Allows players to vote for a cowboy
sm_setcowboy - Allows the Admin or warden to set cowboy as next round
  
set your own custom command. take a look at "sm_cowboy_cmds_***"
```

**ConVars**

```
sm_cowboy_version - Shows the version of the SourceMod plugin MyJailbreak - cowboy
sm_cowboy_enable: 0 - disabled, 1 - enable the cowboy plugin. Default 1
sm_cowboy_setw: 0 - disabled, 1 - allow warden to set next round cowboy. Default 1
sm_cowboy_seta: 0 - disabled, 1 - allow Admin to set next round cowboy round. Default 1
sm_cowboy_flag: Set flag for admin/vip to set this Event Day. Default g
sm_cowboy_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_cowboy_vote: 0 - disabled, 1 - allow player to vote for cowboy. Default 1
sm_cowboy_rounds: Rounds to play in a row. Default 1
sm_cowboy_allow_lr - enable, Last Request on last round
sm_cowboy_weapon: 1 - Revolver / 2 - Dual Barettas. Default 1
sm_cowboy_random: 0 - disabled, 1 - get a random weapon (revolver, duals) ignore: sm_cowboy_weapon. Default 1
sm_cowboy_gravity: 0 - disabled, 1 - enable low Gravity for cowboy. Default 1
sm_cowboy_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
sm_cowboy_roundtime - Roundtime for a single cowboy round in minutes. Default 5
sm_cowboy_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_cowboy_trucetime - Time in seconds damage is disbaled. Default 15
sm_cowboy_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_cowboy_cooldown_day - Rounds until event can be started again. Default 3
sm_cowboy_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set cowboy round
sm_cowboy_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_cowboy_sounds_bling: 0 - disabled, 1 - enable  bling hitsound sounds like tf2. Default 1
sm_cowboy_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/Yeehaw.mp3"
sm_cowboy_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_cowboy_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"

sm_cowboy_cmds_vote - Set your custom chat command for Event voting(!cowboy (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default cow
sm_cowboy_cmds_set - Set your custom chat command for set Event (!setcowboy (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default scow, setcow
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/cowboy.smx  
> /addons/sourcemod/scripting/MyJailbreak/cowboy.sp  
> /addons/sourcemod/translation/MyJailbreak.CowBoy.phrases.txt  
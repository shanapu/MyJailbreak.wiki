This plugin allows players to vote and warden to set next round to catch.  
On Round start cells open an Ts must "runaway". CT must catch and freeze all Ts by knifing.  
Ts can unfreeze Freezed Ts by knife them again.  
CT and T can Sprint with USE-Key (default). 

**Commands**

```
sm_catch - Allows players to vote for a catch 
sm_setcatch - Allows the Admin or warden to set catch as next round
sm_sprint - Start sprinting!
  
set your own custom command. take a look at "sm_catch_cmds_***"
```

**ConVars**

```
sm_catch_version - Shows the version of the SourceMod plugin MyJailbreak - catch
sm_catch_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
sm_catch_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
sm_catch_flag: Set flag for admin/vip to set this Event Day. Default g
sm_catch_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
sm_catch_rounds: Rounds to play in a row
sm_catch_enable: 0 - disabled, 1 - enable the catch plugin. Default 1
sm_catch_freezetime - Time in seconds CTs are freezed. Default 15
sm_catch_overlays_start - Path to the start Overlay DONT TYPE .vmt or .vft
sm_catch_sound_start - Path to the soundfile which should be played for a start.
sm_catch_wallhack - 0 - disabled, 1 - enable wallhack for CT to see freezed enemeys
sm_catch_count - How many times a terror can be catched before he get killed. 0 = T dont get killed ever all T must be catched- Default 0
sm_catch_allow_lr - 0 - disabled, 1 - enable LR for last round and end eventday (need sm_catch_count min 1)
sm_catch_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_catch_sprint_enable: 0 - disabled, 1 - enable ShortSprint. Default 1
sm_catch_sprint_button: 0 - disabled, 1 - enable +use button support. Default 1
sm_catch_sprint_cooldown: Time in seconds the player must wait for the next sprint. Default 10
sm_catch_sprint_speed: Ratio for how fast the player will sprint. Default 1.25
sm_catch_sprint_time: Time in seconds the player will sprint. Default 3.5
sm_catch_roundtime - Roundtime for a single catch round in minutes. Default 5
sm_catch_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_catch_cooldown_day - Rounds until event can be started again. Default 3
sm_catch_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set catch round
sm_catch_overlays_enable: 0 - disabled, 1 - enable freezed overlays. Default 1
sm_catch_stayoverlay: 0 - overlays will removed after 3sec. , 1 - overlays will stay until unfreeze. Default 1
sm_catch_overlayfreeze_path: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/freeze"
sm_catch_sounds_enable: 0 - disabled, 1 - enable un/-Freeze sounds. Default 1
sm_catch_sounds_freeze: Path to the soundfile which should be played on freeze. Default "music/MyJailbreak/freeze.mp3"
sm_catch_sounds_unfreeze: Path to the soundfile which should be played on unfreeze. Default "music/MyJailbreak/unfreeze.mp3"

sm_catch_cmds_vote - Set your custom chat command for Event voting(!catch (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default cat, catchfreeze
sm_catch_cmds_set - Set your custom chat command for set Event(!setcatch (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default  Default
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/catch.smx  
> /addons/sourcemod/scripting/MyJailbreak/catch.sp  
> /addons/sourcemod/translation/MyJailbreak.Catch.phrases.txt  
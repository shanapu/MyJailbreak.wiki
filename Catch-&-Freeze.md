This plugin allows players to vote and warden to set next round to catch.  
On Round start cells open an Ts must "runaway". CT must catch and freeze all Ts by knifing.  
Ts can unfreeze Freezed Ts by knife them again.  
CT and T can Sprint with USE-Key (default). 

**Commands**

```
sm_catch - Allows players to vote for a catch 
sm_setcatch - Allows the Admin or warden to set catch as next round
sm_sprint - Start sprinting!
  
set your own custom command. take a look at "sm_catch_cmd"
```

**ConVars**

```
sm_catch_version - Shows the version of the SourceMod plugin MyJailbreak - catch
sm_catch_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "cat" results in !cat /cat & sm_cat
sm_catch_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
sm_catch_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
sm_catch_flag: Set flag for admin/vip to set this Event Day. Default g
sm_catch_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
sm_catch_rounds: Rounds to play in a row
sm_catch_enable: 0 - disabled, 1 - enable the catch plugin. Default 1
sm_catch_sprint_enable: 0 - disabled, 1 - enable ShortSprint. Default 1
sm_catch_sprint_button: 0 - disabled, 1 - enable +use button support. Default 1
sm_catch_sprint_cooldown: Time in seconds the player must wait for the next sprint. Default 10
sm_catch_sprint_speed: Ratio for how fast the player will sprint. Default 1.25
sm_catch_sprint_time: Time in seconds the player will sprint. Default 3.5
sm_catch_roundtime - Roundtime for a single catch round in minutes. Default 5
sm_catch_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_catch_cooldown_day - Rounds until event can be started again. Default 3
sm_catch_overlays_enable: 0 - disabled, 1 - enable freezed overlays. Default 1
sm_catch_stayoverlay: 0 - overlays will removed after 3sec. , 1 - overlays will stay until unfreeze. Default 1
sm_catch_overlayfreeze_path: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/freeze"
sm_catch_sounds_enable: 0 - disabled, 1 - enable un/-Freeze sounds. Default 1
sm_catch_sounds_freeze: Path to the soundfile which should be played on freeze. Default "music/MyJailbreak/freeze.mp3"
sm_catch_sounds_unfreeze: Path to the soundfile which should be played on unfreeze. Default "music/MyJailbreak/unfreeze.mp3"
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/catch.smx  
> /addons/sourcemod/scripting/MyJailbreak/catch.sp  
> /addons/sourcemod/translation/MyJailbreak.Catch.phrases.txt  
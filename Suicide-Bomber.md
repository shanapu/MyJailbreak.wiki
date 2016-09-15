This plugin allows players to vote and warden to set next round to Suicide Bomber.  
On Round start CTs got time to hide before cells open and Ts got Suicide bombs to kill all CT.  
CT and T can Sprint with USE-Key (default).  

**Commands**

```
sm_suicidebomber - Allows players to vote for a duckhunt
sm_setsuicidebomber - Allows the Admin or warden to set Suicide Bomber as next round
sm_sprint - Start sprinting!
sm_makeboom - Suicide with bomb.
```  
set your own custom command. take a look at "sm_suicidebomber_cmds_***"


**ConVars**

```
sm_suicidebomber_version - Shows the version of the SourceMod plugin MyJailbreak - Suicide Bomber
sm_suicidebomber_enable: 0 - disabled, 1 - enable the plugin. Default 1
sm_suicidebomber_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
sm_suicidebomber_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
sm_suicidebomber_flag: Set flag for admin/vip to set this Event Day. Default g
sm_suicidebomber_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
sm_suicidebomber_rounds: Rounds to play in a row
sm_suicidebomber_key: 1 - Inspect(look) weapon / 2 - walk / 3 - Secondary Attack. Default 1
sm_suicidebomber_standstill: 0 - disabled, 1 - standstill(cant move) on Activate bomb. Default 0
sm_suicidebomber_bomb_radius: Radius for bomb damage. Default 200
sm_suicidebomber_sprint_enable: 0 - disabled, 1 - enable ShortSprint. Default 1
sm_suicidebomber_sprint_button: 0 - disabled, 1 - enable +use button support. Default 1
sm_suicidebomber_sprint_cooldown: Time in seconds the player must wait for the next sprint. Default 10
sm_suicidebomber_sprint_speed: Ratio for how fast the player will sprint. Default 1.25
sm_suicidebomber_sprint_time: Time in seconds the player will sprint. Default 3.5
sm_suicidebomber_roundtime - Roundtime for a single Suicide Bomber round in minutes. Default 5
sm_suicidebomber_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_suicidebomber_hidetime - Time to hide. Default 20
sm_suicidebomber_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_suicidebomber_cooldown_day - Rounds until event can be started again. Default 3
sm_suicidebomber_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set suicide round
sm_suicidebomber_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_suicidebomber_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"
sm_suicidebomber_sounds_suicidebomber - Path to the soundfile which should be played on activate bomb. Default "music/MyJailbreak/suicidebomber.mp3"
sm_suicidebomber_sounds_boom - Path to the soundfile which should be played on detonation. Default "music/MyJailbreak/boom.mp3"
sm_suicidebomber_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_suicidebomber_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"

sm_suicidebomber_cmds_vote - Set your custom chat commands for Event voting(!suicidebomber (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default suicide, jihad, bomber
sm_suicidebomber_cmds_set - Set your custom chat commands for set Event(!setsuicidebomber (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default ssuicidebomber, ssuicide, sbomber, sjihad, setjihad
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/suicidebomber.smx  
> /addons/sourcemod/scripting/MyJailbreak/suicidebomber.sp  
> /addons/sourcemod/translation/MyJailbreak.SuicideBomber.phrases.txt  
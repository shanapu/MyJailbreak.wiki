This plugin allows players to vote and warden to set next rounds to zombie escape.  
On Round start Ts spawn in open cells with weapons & weaponmenu. CT are zombies with a zombie model, and increased HP per enemey.  
Zombies freezed for 35sec (default) so T can hide &/or climb. Zombies got wallhack and nightvision. 

**Commands**

```
sm_zombie - Allows players to vote for a Zombie 
sm_setzombie - Allows the Admin or warden to set Zombie as next round
```
set your own custom command. take a look at "sm_zombie_cmds_***"


**ConVars**

```
sm_zombie_version - Shows the version of the SourceMod plugin MyJailbreak - Zombie
sm_zombie_setw: 0 - disabled, 1 - allow warden to set next round zombie. Default 1
sm_zombie_seta: 0 - disabled, 1 - allow Admin to set next round zombie round. Default 1
sm_zombie_flag: Set flag for admin/vip to set this Event Day. Default g
sm_zombie_vote: 0 - disabled, 1 - allow player to vote for zombie. Default 1
sm_zombie_enable: 0 - disabled, 1 - enable the zombie plugin. Default 1
sm_zombie_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_zombie_rounds: Rounds to play in a row. Default 1
sm_zombie_allow_lr - enable, Last Request on last round
sm_zombie_roundtime - Roundtime for a single zombie round in minutes. Default 5
sm_zombie_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
sm_zombie_freezetime - Time in seconds Zombies freezed. Default 35
sm_zombie_glow: 0 - disabled, 1 - enable Glow effect for humans
sm_zombie_glow_mode: 1 - human contours with wallhack for zombies, 2 - human glow effect without wallhack for zombies
sm_zombie_hp: HP the Zombies got on Spawn. Default 4000
sm_zombie_zombie_hp_extra - HP the zombie get additional per extra human. Default 1000
sm_zombie_human_hp: HP the Humans got on Spawn. Default 65
sm_zombie_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_zombie_cooldown_day - Rounds until event can be started again. Default 3
sm_zombie_cooldown_admin: 0 - disabled, 1 - ignore the cooldown when admin/vip set zombie round
sm_zombie_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
sm_zombie_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/zombie.mp3"
sm_zombie_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
sm_zombie_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/zombie"
sm_zombie_model: Path to the model for zombies. Default "models/player/custom_player/zombie/revenant/revenant_v2.mdl"

sm_zombie_cmds_vote - Set your custom chat command for Event voting(!zombie (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default zd, zomb, z
sm_zombie_cmds_set - Set your custom chat command for set Event(!setzombie (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default sz, szd, szombie

recomment for sm_zombie_glow "1", put sv_force_transmit_players "1" to your .cfg
```

![](http://shanapu.de/myjb/zombie-2.jpg )![](http://shanapu.de/myjb/zombie-1.jpg )


**Files**

> /addons/sourcemod/plugins/MyJailbreak/zombie.smx  
> /addons/sourcemod/scripting/MyJailbreak/zombie.sp  
> /addons/sourcemod/translation/MyJailbreak.Zombie.phrases.txt  
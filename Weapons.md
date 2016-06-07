***Zombie***  
This plugin allows players to vote and warden to set next rounds to zombie escape.  
On Round start Ts spawn in open cells with weapons & weaponmenu. CT are zombies with a zombie model, and with 8500 HP.  
Zombies freezed for 35sec (default) so T can hide &/or climb.  

**Commands**

```
sm_zombie - Allows players to vote for a Zombie 
sm_setzombie - Allows the Admin or warden to set Zombie as next round
```
set your own custom command. take a look at "sm_zombie_cmd"


**ConVars**

```
sm_zombie_version - Shows the version of the SourceMod plugin MyJailbreak - Zombie
sm_zombie_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "zd" results in !zd /zd & sm_zd
sm_zombie_setw: 0 - disabled, 1 - allow warden to set next round zombie. Default 1
sm_zombie_seta: 0 - disabled, 1 - allow Admin to set next round zombie round. Default 1
sm_zombie_vote: 0 - disabled, 1 - allow player to vote for zombie. Default 1
sm_zombie_enable: 0 - disabled, 1 - enable the zombie plugin. Default 1
sm_zombie_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
sm_zombie_rounds: Rounds to play in a row. Default 1
sm_zombie_roundtime - Roundtime for a single zombie round in minutes. Default 5
sm_zombie_freezetime - Time in seconds Zombies freezed. Default 35
sm_zombie_hp: HP the Zombies got on Spawn. Default 8500
sm_zombie_human_hp: HP the Humans got on Spawn. Default 65
sm_zombie_cooldown_start - Rounds until event can be start after mapchange. Default 3
sm_zombi
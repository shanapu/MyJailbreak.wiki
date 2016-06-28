This plugins allows players to take control over the prison as warden/Headguard/Commander.  
Chat, hud & sound notifications about warden / no warden. Vote to retire the warden.  
 Colorized warden and define the color. Set warden Model and icon above head.   
Open & close cell doors & automatic open. Mute terroist for a amoung of time or round end.   
Gun plant prevention - CT can drop weapons only on round beginn without punishment & report to warden.   
Use Zeus as Handcuffs and move the cuffed T around. 
When a terror get cuffed, there is a chance of 1:5(default) the terror gets a paperclip. If he got one, terror will get a message and hear a sound(unlocking) after a random time between 15-35 seconds he gets a message whether he unlocked the cuffs, there is a change of 1(default), or broke the paperclip. On unlock a sound will played for all player.
Give warden laser pointer & drawer(LaZzZers) with menu to choose color. Warden can toggle drawer for terrorists. 
Set different countdowns (start/stop) with overlays, sound & chat notifications.  
Start a MathQuiz with endtimer & show the player with the first right answer.   
Toggle Friendly Fire & No Block. Kill/pick a random T (excluding rebels & last T) with different kill effects(Lighting,Timebomb,Firebomb).

**Commands**  

```
sm_warden_version - Shows the version of the SourceMod plugin MyJailbreak warden
sm_warden_enable: 0 - disabled, 1 - enable the warden plugin. Default 1
sm_warden_cmd: Set your custom chat command for become warden. no need for sm_ or ! . Default "simon" results in !simon /simon & sm_simon
sm_warden_become: 0 - disabled, 1 - enable !w / !warden - player can choose to be warden. If disabled you should need sm_warden_choose_random 1. Default 1
sm_warden_choose_random: 0 - disabled, 1 - enable pic random warden if there is still no warden after sm_warden_choose_time. Default 1
sm_warden_choose_time: Time in seconds a random warden will picked when no warden was set. need sm_warden_choose_random 1. Default 20
sm_warden_stay: 0 - disabled, 1 - warden will stay after round end. Default 1
sm_warden_vote: 0 - disabled, 1 - enable player vote against warden. Default 1
sm_warden_better_notifications: 0 - disabled , 1 - will use hint and center say for better notifications. Default 1
sm_warden_icon_enable: 0 - disabled , 1 - enable the icon above the wardens head. Default 1
sm_warden_icon: Path to the floating warden icon DONT TYPE .vmt or .vft. Default: "decals/MyJailbreak/warden"
sm_warden_noblock: 0 - disabled, 1 - enable setable noblock for warden. Default 1
sm_warden_noblock_mode: 0 - collision only between CT & T , 1 - collision within a team. Default 1
sm_warden_ff: 0 - disabled, 1 - enable warden switch friendly fire. Default 1
sm_warden_extend: 0- disabled, 1- Allows the warden to extend the roundtime. Default 1
sm_warden_extend_limit: How many time a warden can extend the round?. Default 2
sm_warden_mute: 0 - disabled, 1 - Allow the warden to mute T-side player. Default 1
sm_warden_mute_round: 0 - disabled, 1 - Allow the warden to mute a player until roundend. Default 1
sm_warden_muteimmuntiy: Set flag for admin/vip mute immunity. No flag = immunity for all. so don't leave blank! Default a
sm_warden_gunplant: 0 - disabled, 1 - enable Gun plant prevention. Default 1
sm_warden_gunnodrop: 0 - disabled, 1 -  disallow gun dropping for ct. Default 0
sm_warden_gunremove: 0 - disabled, 1 - remove planted guns. Default 1
sm_warden_gunremove_time: Time in seconds to pick up gun again before. Default 5
sm_warden_gunslap: 0 - disabled, 1 - Slap the CT for dropping a gun. Default 1
sm_warden_gunslap_dmg: Amoung of HP losing on slap for dropping a gun. Default 10
sm_warden_backstab: 0 - disabled, 1 - enable backstab protection for warden. Default 1
sm_warden_backstab_number: How many time a warden get protected? 0 - alltime. Default 1
sm_warden_backstab_flag: Set flag for admin/vip to get warden backstab protection. No flag = feature is available for all players! Default ""
sm_warden_handcuffs: 0 - disabled, 1 - enable  handcuffs. Default 1
sm_warden_handcuffs_number: How many handcuffs a warden got? Default 2
sm_warden_handcuffs_lr: 0 - disabled, 1 - free cuffed terrorists on LR. Default 1
sm_warden_handcuffs_ct: 0 - disabled, 1 - Warden can also handcuff CTs. Default 1
sm_warden_handcuffs_paperclip_chance: Set the chance (1:x) a cuffed Terroris get a paperclip to free themself. Default 5
sm_warden_handcuffs_unlock_chance: Set the chance (1:x) a cuffed Terroris who has a paperclip to free themself. Default 3
sm_warden_handcuffs_unlock_mintime: Min. Time in seconds Ts need free themself with a paperclip. Default 15
sm_warden_handcuffs_unlock_maxtime: Max. Time in seconds Ts need free themself with a paperclip. Default 35
sm_warden_handcuffs_flag: Set flag for admin/vip must have to get access to paperclip. No flag = feature is available for all players! Default ""
sm_warden_overlays_cuffs: Path to the cuffs Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/cuffs"
sm_warden_random: 0 - disabled, 1 - enable kill a random t for warden. Default 1
sm_warden_random_mode: 1 - all random / 2 - Thunder / 3 - Timebomb / 4 - Firebomb / 5 - NoKill (1,3,4 needs funcommands.smx enabled). Default 2
sm_warden_bulletsparks: 0 - disabled, 1 - enable Warden bulletimpact sparks
sm_warden_bulletsparks_flag: Set flag for admin/vip to get warden bulletimpact sparks. No flag = feature is available for all players! Default ""
sm_warden_marker: 0 - disabled, 1 - enable warden advanced markers. Default 1
sm_warden_laser: 0 - disabled, 1 - enable warden Laser Pointer with +E. Default 1
sm_warden_laser_flag: Set flag for admin/vip to get warden laser pointer. No flag = feature is available for all players! Default ""
sm_warden_drawer: 0 - disabled, 1 - enable warden Drawer with +E. Default 1
sm_warden_drawer_terror: 0 - disabled, 1 - allow warden to toggle Drawer for Terrorist. Default 1
sm_warden_drawer_flag: Set flag for admin/vip to get warden drawer access. No flag = feature is available for all players! Default ""
sm_warden_math: 0 - disabled, 1 - enable mathquiz for warden. Default 1
sm_warden_math_min: What should be the minimum number for questions. Default 1
sm_warden_math_max: What should be the maximum number for questions. Default 100
sm_warden_math_mode: 0 - only addition & subtraction, 1 - addition, subtraction, multiplication & division. Default 1
sm_warden_countdown: 0 - disabled, 1 - enable countdown for warden. Default 1
sm_warden_overlays_enable: 0 - disabled, 1 - enable overlay for countdown. Default 1
sm_warden_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"
sm_warden_overlays_stop: Path to the stop Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/stop"
sm_warden_model: 0 - disabled, 1 - enable warden model. Default 1
sm_warden_model_path:Path to the model for zombies. Default "models/player/custom_player/legacy/security/security.mdl"
sm_warden_color_enable: 0 - disabled, 1 - enable colored warden. Default 1
sm_warden_color_random: 0 - disabled, 1 - enable warden rainbow colored. Default 1
sm_warden_color_red - What color to turn the warden into (set R, G and B values to 0 to disable). Default 0
sm_warden_color_green - What color to turn the warden into (rGb): x - green value. Default 0
sm_warden_color_blue - What color to turn the warden into (rgB): x - blue value. Default 255
sm_warden_sounds_enable: 0 - disabled, 1 - Play a sound when a player become warden or warden leaves. Default 1
sm_warden_sounds_warden - Path to the soundfile which should be played for a new warden. Default "music/MyJailbreak/warden.mp3"
sm_warden_sounds_unwarden - Path to the soundfile which should be played when there is no warden anymore. Default "music/MyJailbreak/unwarden.mp3"
sm_warden_sounds_start - Path to the soundfile which should be played for a start countdown. Default "music/MyJailbreak/start.mp3"
sm_warden_sounds_stop - Path to the soundfile which should be played for a stop countdown. Default "music/MyJailbreak/stop.mp3"
sm_warden_open_enable: 0 - disabled, 1 - warden can open/close cell doors. Default 1
sm_warden_open_time_enable: 0 - disabled, 1 - cell doors will open automatic after sm_warden_open_time. Default 1
sm_warden_open_time - Time in seconds for open doors on round start automaticly. Default 60
sm_warden_open_time_warden: 0 - disabled, 1 - doors open automatic after sm_warden_open_time although there is a warden. needs sm_warden_open_time_enable 1. Default 1
```
set your own custom command. take a look at "sm_warden_cmd"

**AdminCommands // ADMFLAG_GENERIC**  
```
sm_sw / sm_setwarden - Allows the Admin to set a player to warden
sm_rw / sm_removewarden - Allows the Admin to remove a player from warden
sm_fw / sm_firewarden - Allows the Admin to remove a player from warden
```

**ConVars**  

```
sm_warden_version - Shows the version of the SourceMod plugin MyJailbreak warden
sm_warden_enable: 0 - disabled, 1 - enable the warden plugin. Default 1
sm_warden_cmd: Set your custom chat command for become warden. no need for sm_ or ! . Default "simon" results in !simon /simon & sm_simon
sm_warden_become: 0 - disabled, 1 - enable !w / !warden - player can choose to be warden. If disabled you should need sm_warden_choose_random 1. Default 1
sm_warden_choose_random: 0 - disabled, 1 - enable pic random warden if there is still no warden after sm_warden_choose_time. Default 1
sm_warden_choose_time: Time in seconds a random warden will picked when no warden was set. need sm_warden_choose_random 1. Default 20
sm_warden_stay: 0 - disabled, 1 - warden will stay after round end. Default 1
sm_warden_vote: 0 - disabled, 1 - enable player vote against warden. Default 1
sm_warden_better_notifications: 0 - disabled , 1 - will use hint and center say for better notifications. Default 1
sm_warden_icon_enable: 0 - disabled , 1 - enable the icon above the wardens head. Default 1
sm_warden_icon: Path to the floating warden icon DONT TYPE .vmt or .vft. Default: "decals/MyJailbreak/warden"
sm_warden_noblock: 0 - disabled, 1 - enable setable noblock for warden. Default 1
sm_warden_noblock_mode: 0 - collision only between CT & T , 1 - collision within a team. Default 1
sm_warden_ff: 0 - disabled, 1 - enable warden switch friendly fire. Default 1
sm_warden_extend: 0- disabled, 1- Allows the warden to extend the roundtime. Default 1
sm_warden_mute: 0 - disabled, 1 - Allow the warden to mute T-side player. Default 1
sm_warden_mute_round: 0 - disabled, 1 - Allow the warden to mute a player until roundend. Default 1
sm_warden_gunplant: 0 - disabled, 1 - enable Gun plant prevention. Default 1
sm_warden_gunnodrop: 0 - disabled, 1 -  disallow gun dropping for ct. Default 0
sm_warden_gunremove: 0 - disabled, 1 - remove planted guns. Default 1
sm_warden_gunremove_time: Time in seconds to pick up gun again before. Default 5
sm_warden_gunslap: 0 - disabled, 1 - Slap the CT for dropping a gun. Default 1
sm_warden_gunslap_dmg: Amoung of HP losing on slap for dropping a gun. Default 10
sm_warden_handcuffs: 0 - disabled, 1 - enable  handcuffs. Default 1
sm_warden_handcuffs_number: How many handcuffs a warden got? Default 2
sm_warden_handcuffs_lr: 0 - disabled, 1 - free cuffed terrorists on LR. Default 1
sm_warden_handcuffs_ct: 0 - disabled, 1 - Warden can also handcuff CTs. Default 1
sm_warden_overlays_cuffs: Path to the cuffs Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/cuffs"
sm_warden_random: 0 - disabled, 1 - enable kill a random t for warden. Default 1
sm_warden_random_mode: 1 - all random / 2 - Thunder / 3 - Timebomb / 4 - Firebomb / 5 - NoKill (1,3,4 needs funncommands.smx enabled). Default 2
sm_warden_bulletsparks: 0 - disabled, 1 - enable Warden bulletimpact sparks
sm_warden_marker: 0 - disabled, 1 - enable warden advanced markers. Default 1
sm_warden_laser: 0 - disabled, 1 - enable warden Laser Pointer with +E. Default 1
sm_warden_drawer: 0 - disabled, 1 - enable warden Drawer with +E. Default 1
sm_warden_drawer_terror: 0 - disabled, 1 - allow warden to toggle Drawer for Terrorist. Default 1
sm_warden_math: 0 - disabled, 1 - enable mathquiz for warden. Default 1
sm_warden_math_min: What should be the minimum number for questions. Default 1
sm_warden_math_max: What should be the maximum number for questions. Default 100
sm_warden_math_mode: 0 - only addition & subtraction, 1 - addition, subtraction, multiplication & division. Default 1
sm_warden_math_time: Time in seconds to give a answer to a question. Default 20
sm_warden_countdown: 0 - disabled, 1 - enable countdown for warden. Default 1
sm_warden_overlays_enable: 0 - disabled, 1 - enable overlay for countdown. Default 1
sm_warden_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"
sm_warden_overlays_stop: Path to the stop Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/stop"
sm_warden_model: 0 - disabled, 1 - enable warden model. Default 1
sm_warden_model_path:Path to the model for zombies. Default "models/player/custom_player/legacy/security/security.mdl"
sm_warden_color_enable: 0 - disabled, 1 - enable colored warden. Default 1
sm_warden_color_random: 0 - disabled, 1 - enable warden rainbow colored. Default 1
sm_warden_color_red - What color to turn the warden into (set R, G and B values to 0 to disable). Default 0
sm_warden_color_green - What color to turn the warden into (rGb): x - green value. Default 0
sm_warden_color_blue - What color to turn the warden into (rgB): x - blue value. Default 255
sm_warden_sounds_enable: 0 - disabled, 1 - Play a sound when a player become warden or warden leaves. Default 1
sm_warden_sounds_warden - Path to the soundfile which should be played for a new warden. Default "music/MyJailbreak/warden.mp3"
sm_warden_sounds_unwarden - Path to the soundfile which should be played when there is no warden anymore. Default "music/MyJailbreak/unwarden.mp3"
sm_warden_sounds_start - Path to the soundfile which should be played for a start countdown. Default "music/MyJailbreak/start.mp3"
sm_warden_sounds_stop - Path to the soundfile which should be played for a stop countdown. Default "music/MyJailbreak/stop.mp3"
sm_warden_open_enable: 0 - disabled, 1 - warden can open/close cell doors. Default 1
sm_warden_open_time_enable: 0 - disabled, 1 - cell doors will open automatic after sm_warden_open_time. Default 1
sm_warden_open_time - Time in seconds for open doors on round start automaticly. Default 60
sm_warden_open_time_warden: 0 - disabled, 1 - doors open automatic after sm_warden_open_time although there is a warden. needs sm_warden_open_time_enable 1. Default 1
```


![](http://shanapu.de/myjb/warden.jpg)  
  
![](http://shanapu.de/myjb/sparks.jpg)  
  
[![marker video](http://shanapu.de/myjb/marker.jpg)](http://www.youtube.com/watch?v=tp6k_Q6K37c)  
  
[![handcuffs video](http://shanapu.de/myjb/cuffs.jpg)](http://www.youtube.com/watch?v=-KkQ3hs0dsU)  

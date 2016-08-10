This plugins allows players to take control over the prison as warden/Headguard/Commander.
* Chat, hud & sound notifications about warden / no warden. 
* Vote to retire the warden.  
* Colorized warden and define the color. Set warden Model and icon above head.   
* Open & close cell doors & automatic open. 
* Mute terrorist for a amoung of time or round end.   
* Gun plant prevention - CT can drop weapons only on round beginn without punishment & report to warden.   
* Use Zeus as Handcuffs and move the cuffed T around. 
     * When a terror get cuffed, there is a chance of 1:5(default) the terror gets a paperclip. If he got one, terror will get a message and hear a sound(unlocking) after a random time between 15-35 seconds he gets a message whether he unlocked the cuffs, there is a change of 1(default), or broke the paperclip. On unlock a sound will played for all player.
* Give warden laser pointer & drawer(LaZzZers) with menu to choose color. Warden can toggle drawer for terrorists. 
* Set different countdowns (start/stop) with overlays, sound & chat notifications.  
* Start a MathQuiz with endtimer & show the player with the first right answer.   
* Toggle Friendly Fire & No Block. Kill/pick a random T (excluding rebels & last T) with different kill effects(Lighting,Timebomb,Firebomb).
* Count Player In Wardens radius. 
* Mark or UnMark a player as Rebel. 
* Automute Player when warden Talks.
  
**Commands**  

```
sm_w / sm_warden - Allows the player taking the charge over prisoners
sm_com / sm_commander - Allows the player taking the charge over prisoners
sm_hg / sm_headguard - Allows the player taking the charge over prisoners
sm_uw / sm_unwarden - Allows the player to retire from the position
sm_uc / sm_uncommander - Allows the player to retire from the position
sm_uhg / sm_unheadguard - Allows the player to retire from the position
sm_vw / sm_votewarden / sm_vetowarden - Allows the player to vote to retire warden
sm_open - Allows the warden to open the cell doors
sm_close - Allows the warden to close the cell doors
sm_sparks - Allows Warden to toggle on/off the wardens bullet sparks
sm_laser - Allows the warden to toggle the wardens Laser pointer
sm_extend - Allows the warden to extend the roundtime
sm_drawer - Allows the warden to toggle the wardens Drawer
sm_noblockn - Allows the warden to toggle no block 
sm_setff - Allows player to see the state and the warden to toggle friendly fire
sm_cdmenu - Allows the warden to open the Countdown Menu
sm_cdstart - Allows the warden to start a START Countdown! (start after 10sec.) - start without menu
sm_cdstop - Allows the warden to start a STOP Countdown! (stop after 20sec.) - start without menu
sm_cdstartstop - Allows the warden to start a START/STOP Countdown! (start after 10sec./stop after 20sec.) - start without menu
sm_cdcancel - Allows the warden to cancel a running Countdown disabled / bugged
sm_killrandom - Allows the warden to kill a random T
sm_math - Allows the warden to start a MathQuiz. Show player with first right Answer
sm_wmute - Allows the warden to mute a terrorist
sm_wunmute - Allows the warden to unmute a muted terrorist
sm_markrebel - Allows Warden to mark/unmark prisoner as rebel
sm_count - Allows Warden to count the prisoners in his radius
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
sm_warden_handcuffs_distance- How many meters distance from warden to handcuffed T to pick up?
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
sm_warden_painter: 0 - disabled, 1 - enable warden Painter with +E. Default 1
sm_warden_painter_terror: 0 - disabled, 1 - allow warden to toggle Painter for Terrorist. Default 1
sm_warden_painter_flag: Set flag for admin/vip to get warden painter access. No flag = feature is available for all players! Default ""
sm_warden_math: 0 - disabled, 1 - enable mathquiz for warden. Default 1
sm_warden_math_min: What should be the minimum number for questions. Default 1
sm_warden_math_max: What should be the maximum number for questions. Default 100
sm_warden_math_mode: 0 - only addition & subtraction, 1 - addition, subtraction, multiplication & division. Default 1
sm_warden_countdown: 0 - disabled, 1 - enable countdown for warden. Default 1
sm_warden_countdown_overlays_enable - enable overlays for countdown
sm_warden_countdown_overlays_start - Path to the start Overlay  DONT TYPE .vmt or .vft
sm_warden_countdown_overlays_stop - Path to the stop Overlay DONT TYPE .vmt or .vft
sm_warden_math_overlays_enable - enable overlays for math quiz
sm_warden_math_overlays_stop - Path to the stop Overlay DONT TYPE .vmt or .vft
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
sm_warden_countdown_sounds_enable - enable sounds for countdown
sm_warden_countdown_sounds_start - Path to the soundfile which should be played for a start countdown.
sm_warden_countdown_sounds_stop - Path to the soundfile which should be played for stop countdown.
sm_warden_math_sounds_enable - enable sounds for math quiz
sm_warden_math_sounds_stop - Path to the soundfile which should be played for stop countdown.
sm_warden_open_enable: 0 - disabled, 1 - warden can open/close cell doors. Default 1
sm_warden_open_time_enable: 0 - disabled, 1 - cell doors will open automatic after sm_warden_open_time. Default 1
sm_warden_open_time - Time in seconds for open doors on round start automaticly. Default 60
sm_warden_open_time_warden: 0 - disabled, 1 - doors open automatic after sm_warden_open_time although there is a warden. needs sm_warden_open_time_enable 1. Default 1
sm_warden_disarm - 0 - disabled, 1 - enable disarm weapon on shot the arms/hands
sm_warden_disarm_mode - 1 - Only warden can disarm, 2 - All CT can disarm, 3 - Everyone can disarm (CT & T)
sm_warden_disarm_drop - 1 - weapon will drop, 2 - weapon  disappears
sm_warden_roundtime_reminder - 0 - disabled, 1 - announce remaining round time in chat & hud 3min,2min,1min,30sec before roundend
sm_warden_mark_rebel - 0 - disabled, 1 - enable allow warden to mark/unmark prisoner as rebel (hosties)
sm_warden_talkover - 0 - disabled, 1 - temporary mutes all client when the warden speaks
sm_warden_talkover_team - 0 - mute prisoner & guards on talkover, 1 - only mute prisoners on talkover
sm_warden_counter - 0 - disabled, 1 - Allow the warden count player in radius
sm_warden_counter_radius - Radius in meter to count prisoners inside
sm_warden_counter_mode - 1 - Show prisoner count in chat / 2 - Show prisoner count in HUD / 3 - Show prisoner count in chat & HUD / 4 - Show names in Menu / 5 - Show prisoner count in chat & show names in Menu / 6 - Show prisoner count in HUD & show names in Menu / 7 - Show prisoner count in chat & HUD & show names in Menu
sm_warden_icon_ct_enable - 0 - disabled, 1 - enable the icon above the guards head
sm_warden_icon_ct - Path to the guard icon DONT TYPE .vmt or .vft
sm_warden_icon_t_enable - 0 - disabled, 1 - enable the icon above the prisoner head
sm_warden_icon_t - Path to the prisoner icon DONT TYPE .vmt or .vft
```


![](http://shanapu.de/myjb/warden.jpg)  
  
![](http://shanapu.de/myjb/sparks.jpg)  

![](http://shanapu.de/myjb/icons.jpg)
  
[![marker video](http://shanapu.de/myjb/marker.jpg)](http://www.youtube.com/watch?v=tp6k_Q6K37c)  
  
[![handcuffs video](http://shanapu.de/myjb/cuffs.jpg)](http://www.youtube.com/watch?v=-KkQ3hs0dsU)  

**Files**

> /addons/sourcemod/plugins/MyJailbreak/warden.smx  
> /addons/sourcemod/scripting/MyJailbreak/warden.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/backstab.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/bulletsparks.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/celldoors.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/color.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/countdown.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/counter.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/disarm.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/extendtime.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/friendlyfire.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/gundrop.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/handcuffs.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/icon.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/laser.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/marker.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/math.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/mute.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/noblock.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/painter.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/randomkill.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/rebel.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Warden/reminder.sp 
> /addons/sourcemod/translation/MyJailbreak.Warden.phrases.txt  
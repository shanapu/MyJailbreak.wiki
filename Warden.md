This plugins allows players to take control over the prison as warden/headguard/commander.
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
* Shoot weapons on ground to remove them.
* Determine a deputy with various warden features.
  
**Commands**  

```
sm_warden - Allows the player taking the charge over prisoners
sm_unwarden - Allows the player to retire from the position
sm_deputy - Allows the warden to choose a deputy or a player to become deputy.
sm_undeputy - Allows the warden to remove the deputy and the deputy to retire from the position.
sm_vetowarden - Allows the player to vote to retire warden
sm_open - Allows the warden to open the cell doors
sm_close - Allows the warden to close the cell doors
sm_sparks - Allows Warden to toggle on/off the wardens bullet sparks
sm_laser - Allows the warden to toggle the wardens Laser pointer
sm_extend - Allows the warden to extend the roundtime
sm_Painter - Allows the warden to toggle the wardens Painter
sm_noblock - Allows the warden to toggle no block 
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
sm_count - Allows Warden to count the prisoners in his field of view
```
set your own custom command. take a look at "sm_warden_cmds_FEATURENAME"
  
**AdminCommands // ADMFLAG_GENERIC**  
```
sm_setwarden - Allows the Admin to set a player to warden
sm_removewarden - Allows the Admin to remove a player from warden
sm_removedeputy - Allows the admin to remove the deputy
```
set your own custom admin command. take a look at "sm_warden_cmds_FEATURENAME"
  
**ConVars**  

```
sm_warden_version - Shows the version of the SourceMod plugin MyJailbreak warden
sm_warden_enable: 0 - disabled, 1 - enable the warden plugin. Default 1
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
sm_warden_mute_default - 0 - disabled, 1 - Prisoners are muted on roundstart by default. Warden have to unmute them. Default 0
sm_warden_mute_round: 0 - disabled, 1 - Allow the warden to mute a player until roundend. Default 1
sm_warden_talkover_dead - 0 - mute death & alive player on talkover, 1 - only mute alive player on talkover. Default 0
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
sm_warden_model_path:Path to the model for warden. Default "models/player/custom_player/legacy/security/security.mdl"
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
sm_warden_disarm_mode- 1 - Only warden can disarm, 2 - warden & deputy can disarm, 3 - All CT can disarm, 4 - Everyone can disarm (CT & T)
sm_warden_disarm_drop - 1 - weapon will drop, 2 - weapon disappears
sm_warden_roundtime_reminder - 0 - disabled, 1 - announce remaining round time in chat & hud 3min,2min,1min,30sec before roundend
sm_warden_mark_rebel - 0 - disabled, 1 - enable allow warden to mark/unmark prisoner as rebel (hosties)
sm_warden_talkover - 0 - disabled, 1 - temporary mutes all client when the warden speaks
sm_warden_talkover_team - 0 - mute prisoner & guards on talkover, 1 - only mute prisoners on talkover
sm_warden_counter - 0 - disabled, 1 - Allow the warden count player in radius
sm_warden_counter_mode - 1 - Show prisoner count in chat / 2 - Show prisoner count in HUD / 3 - Show prisoner count in chat & HUD / 4 - Show names in Menu / 5 - Show prisoner count in chat & show names in Menu / 6 - Show prisoner count in HUD & show names in Menu / 7 - Show prisoner count in chat & HUD & show names in Menu
sm_warden_icon_ct_enable - 0 - disabled, 1 - enable the icon above the guards head
sm_warden_icon_ct - Path to the guard icon DONT TYPE .vmt or .vft
sm_warden_icon_t_enable - 0 - disabled, 1 - enable the icon above the prisoner head
sm_warden_icon_t - Path to the prisoner icon DONT TYPE .vmt or .vft
sm_warden_shootguns_enable, 0 - disabled, 1 - enable shoot guns on ground to remove.
sm_warden_shootguns_mode, 1 - only warden / 2 - warden & deputy / 3 - warden, deputy & ct / 4 - all player.
  
sm_warden_deputy_enable - 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin
sm_warden_deputy_set - 0 - disabled, 1 - enable !w / !deputy - warden can choose his deputy.
sm_warden_deputy_become - 0 - disabled, 1 - enable !w / !deputy - player can choose to be deputy.
sm_warden_deputy_model - 0 - disabled, 1 - enable deputy model
sm_warden_deputy_model_path -  Path to the model for deputy. Default "models/player/custom_player/kuristaja/jailbreak/guard3/guard3.mdl"
sm_warden_deputy_warden_dead - 0 - Deputy will removed on warden death, 1 - Deputy will be new warden
sm_warden_backstab_deputy - 0 - disabled, 1 - enable backstab protection for deputy, too
sm_warden_bulletsparks_deputy - 0 - disabled, 1 - enable smaller bulletimpact sparks for deputy, too
sm_warden_open_deputy - 0 - disabled, 1 - deputy can open/close cells
sm_warden_color_red_deputy - What color to turn the deputy into (set R, G and B values to 255 to disable) (Rgb)
sm_warden_color_green_deputy - What color to turn the deputy into (rGb): x - green value
sm_warden_color_blue_deputy - What color to turn the deputy into (rgB): x - blue value
sm_warden_countdown_deputy - 0 - disabled, 1 - enable countdown for deputy, too
sm_warden_counter_deputy - 0 - disabled, 1 - Allow the deputy count player in radius, too
sm_warden_extend_deputy - 0 - disabled, 1 - enable the 'extend the roundtime'-feature for deputy,too
sm_warden_ff_deputy - 0 - disabled, 1 - enable switch ff for the deputy, too
sm_warden_handcuffs_deputy - 0 - disabled, 1 - enable handcuffs for deputy, too
sm_warden_icon_deputy_enable - 0 - disabled, 1 - enable the icon above the deputy head
sm_warden_icon_deputy - Path to the deputy icon DONT TYPE .vmt or .vft Default "decals/MyJailbreak/warden-4"
sm_warden_laser_deputy - 0 - disabled, 1 - enable Laser Pointer for Deputy, too
sm_warden_marker_deputy - 0 - disabled, 1 - enable 'advanced markers'-feature for deputy
sm_warden_math_deputy - 0 - disabled, 1 - enable mathquiz for deputy,too
sm_warden_mute_deputy - 0 - disabled, 1 - Allow to mute T-side player for deputy, too
sm_warden_noblock_deputy - 0 - disabled, 1 - enable noblock toggle for deputy, too
sm_warden_painter_deputy - 0 - disabled, 1 - enable 'Warden Painter'-feature for deputy, too
sm_warden_painter_terror_deputy - 0 - disabled, 1 - allow to toggle Painter for Terrorist as deputy, too
sm_warden_random_deputy - 0 - disabled, 1 - enable kill a random t for deputy,too
sm_warden_mark_rebel_deputy - 0 - disabled, 1 - enable 'mark/unmark prisoner as rebel'-feature for deputy, too
  
sm_warden_cmds_become - Set your custom chat commands for become warden(!warden (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
sm_warden_cmds_retire - Set your custom chat commands for retire from warden(!unwarden (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
sm_warden_cmds_veto - Set your custom chat commands for vote against warden(!vetowarden (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
sm_warden_cmds_set - Set your custom chat commands for admins to set a new warden(!setwarden (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands))
sm_warden_cmds_deputy - Set your custom chat command for open menu(!menu (no 'sm_'/'!')(seperate with comma ',')(max. 12 commands). Default "d"
sm_warden_cmds_undeputy - Set your custom chat command for open menu(!menu (no 'sm_'/'!')(seperate with comma ',')(max. 12 commands). Default "ud"
sm_warden_cmds_removedeputy - Set your custom chat commands for admins to remove a warden(!removewarden (no 'sm_'/'!')(seperate with comma ',')(max. 12 commands) Default "rd,fd"
sm_warden_cmds_open - Set your custom chat commands for open cells(!open (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands). Default "o, unlock, cells"
sm_warden_cmds_close - Set your custom chat commands for close cells(!close (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands). Default "lock, shut"
sm_warden_cmds_rebel - Set your custom chat commands for un/mark rebel(!markrebel (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands). Default "sr, srebel, setrebel, rebelmenu"
sm_warden_cmds_randomkill - Set your custom chat commands for become warden(!killrandom (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "randomkill, rk, kr"
sm_warden_cmds_painter - Set your custom chat commands for Painter menu(!painter (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "paint, draw"
sm_warden_cmds_noblock - Set your custom chat command for toggle no block (!noblock (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "block, unblock, collision"
sm_warden_cmds_mute - Set your custom chat commands for become warden(!warden (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "wm, mutemenu"
sm_warden_cmds_unmute - Set your custom chat commands for retire from warden(!unwarden (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "wum, unmutemenu"
sm_warden_cmds_math - Set your custom chat commands for become warden(!math (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "m, quiz
sm_warden_cmds_laser - Set your custom chat command for Laser Pointer.(!laser (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "what, rep, again"
sm_warden_cmds_ff - Set your custom chat commands for set/see friendly fire(!ff is reservered)(!setff (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands). Default "isff, friendlyfire"
sm_warden_cmds_extend - Set your custom chat commands for extend time.(!extend (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "extendtime, moretime"
sm_warden_cmds_counter - Set your custom chat command for counter.(!counter (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)). Default "count, sight"
sm_warden_cmds_countdown - Set your custom chat commands for countdown menu(!cdmenu (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands). Default "cd, countdown, timer"
```


![](http://shanapu.de/myjb/warden.jpg)  
  
![](http://shanapu.de/myjb/sparks.jpg)  

![](http://shanapu.de/myjb/icons-fix.jpg)
  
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
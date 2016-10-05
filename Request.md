Allow terrorists to start a request.
* Refuse a Game - Warden can "open the refusing" and T can refuse a game and get colored & the warden get a listing of all refuser. 
* Request Capitulation/Pardon - T get strip weapons and the warden got Menu to accept this request.   
* Request healing - T get colored and warden gets Menu to accept this request (give Healthshot).  
* Repeat - T can request a repeat of last call & the warden get a listing of all requester.  
* Freekill - a dead terror can report a Freekill. A random admins get the choice of 
     * Respawn the victim
         * Respawn on Death Place
         * Respawn in a Cell
         * Respawn in Front of the Warden
     * Kill the freekiller
     * Set freeday next round
     * Swap the freekiller to terrorist. 
If there is no admin the warden get the report.   
* The CT can give a reason for a T kill.
* Warden can give a personal Freeday a single player for next nonevent round. 

**Commands**

```
sm_request - Open the request menu
sm_refuse - Allows the warden start refusing time and Terrorist to refuse a game
sm_capitulation - Allows a rebeling terrorist to request a capitulate
sm_pardon - Allows a rebeling terrorist to request a capitulate
sm_heal - Allows a Terrorist request healing
sm_repeat - Allows a Terrorist request repeating last call
sm_freekill - Allows a Terrorist report a freekill
sm_givefreeday - Allows the Warden to give a freeday to a player
 
set your own custom command. take a look at "sm_refuse_cmd" "sm_repeat_cmd" "sm_heal_cmd" "sm_capitulation_cmd"
```

**ConVars**

```
sm_request_enable: 0 - disabled, 1 - enable Request Plugin. Default 1
sm_request_sounds_enable: 0 - disabled, 1 -  enable sounds. Default 1
sm_refuse_enable: 0 - disabled, 1 - Enable Refuse. Default 1
sm_refuse_limit: Сount how many times you can use the command
sm_refuse_time: Time after the player gets his normal colors back
sm_refuse_flag: Set flag for VIP to get one more refuse. No flag = feature is available for all players! Default a
sm_refuse_color_red: What color to turn the refusing Terror into (set R, G and B values to 255 to disable) (Rgb): x - red value
sm_refuse_color_green: What color to turn the refusing Terror into (rGb): x - green value
sm_refuse_color_blue: What color to turn the refusing Terror into (rgB): x - blue value
sm_refuse_sound: Path to the soundfile which should be played for a refusing
sm_capitulation_enable: 0 - disabled, 1 - Enable Capitulation. Default 1
sm_capitulation_accept - 0 - disabled, 1 - the warden have to accept capitulation on menupopup Default 1
sm_capitulation_damage - 0 - disabled, 1 - enable Terror make no damage after capitulation
sm_capitulation_timer: Time to decide to accept the capitulation
sm_capitulation_rebel_timer: Time to give a rebel on not accepted capitulation his knife back
sm_capitulation_color_red: What color to turn the capitulation Terror into (set R, G and B values to 255 to disable) (Rgb): x - red value
sm_capitulation_color_green: What color to turn the capitulation Terror into (rGb): x - green value
sm_capitulation_color_blue: What color to turn the capitulation Terror into (rgB): x - blue value
sm_capitulation_sound: Path to the soundfile which should be played for a capitulation
sm_heal_enable: 0 - disabled, 1 - Enable heal. Default 1
sm_heal_limit: Сount how many times you can use the command
sm_heal_check: 0 - disabled, 1 - enable check if player is already full health
sm_heal_flag: Set flag for VIP to get one more heal. No flag = feature is available for all players! Default a
sm_heal_time: Time after the player gets his normal colors back
sm_heal_color_red: What color to turn the heal Terror into (set R, G and B values to 255 to disable) (Rgb): x - red value
sm_heal_color_green: What color to turn the heal Terror into (rGb): x - green value
sm_heal_color_blue: What color to turn the heal Terror into (rgB): x - blue value
sm_repeat_enable: 0 - disabled, 1 -  enable repeat
sm_repeat_flag: Set flag for VIP to get one more repeat. No flag = feature is available for all players! Default a
sm_repeat_limit: Сount how many times you can use the command. Default 2
sm_repeat_sound: Path to the soundfile which should be played for a repeat. Default "music/MyJailbreak/repeat.mp3"
sm_freekill_enable: 0 - disabled, 1 - Enable freekill report. Default 1
sm_freekill_limit: Сount how many times you can report a freekill. Default 2
sm_freekill_respawn: 0 - disabled, 1 - Allow the warden to respawn a Freekill victim. Default 1
sm_freekill_respawn_cell: 0 - cells are still open on respawn, 1 - cells will close on respawn in cell. Default 1
sm_freekill_kill: 0 - disabled, 1 - Allow the warden to Kill a Freekiller. Default 1
sm_freekill_freeday: 0 - disabled, 1 - Allow the admin/warden to set a freeday next round as pardon. Default 1
sm_freekill_swap: 0 - disabled, 1 - Allow the admin/warden to swap a freekiller to terrorist. Default 1
sm_freekill_admin: 0 - disabled, 1 - Report will be send to admins - if there is no admin its send to warden. Default 1
sm_freekill_flag: Set flag for admin/vip get reported freekills to decide. Default g
sm_freekill_warden: 0 - disabled, 1 - Report will be send to Warden if there is no admin. Default 1
sm_freekill_freeday_victim - Allow the warden to set a personal freeday next round as pardon for the victim
sm_freekill_freeday_cmd - Set your custom chat command for give a freeday. no need for sm_ or !
sm_freekill_freeday_color_red - What color to turn the player with freeday into (set R, G and B values to 255 to disable) (Rgb): x - red value
sm_freekill_freeday_color_green - What color to turn the player with freeday into (rGb): x - green value
sm_freekill_freeday_color_blue - What color to turn the player with freeday into (rgB): x - blue value
sm_freekill_freeday_victim_deputy - 0 - disabled, 1 - Allow the deputy to set a personal freeday next round
sm_killreason_enable - CT can answer with a menu the kill reason

sm_request_cmds - Set your custom chat command for requestmenu (!request (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default: req, requestmenu
sm_capitulation_cmds - Set your custom chat command for requestmenu (!capitulate (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default: sur, surrender, capi, capitulate, pardon, p
sm_freekill_cmds_freeday - Set your custom chat command for give a freeday(!givefreeday (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default gfd, setfreeday, sfd
sm_freekill_cmds - Set your custom chat commands for freekill(!freekill (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default fk, reportfk, rfk
sm_heal_cmds - Set your custom chat command for Heal(!heal (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default cure, h, ouch
sm_refuse_cmds - Set your custom chat commands for Refuse(!refuse (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default ref, r
sm_repeat_cmds - Set your custom chat command for Repeat.(!repeat (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default what, rep, again
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/request.smx  
> /addons/sourcemod/scripting/MyJailbreak/request.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/capitulation.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/freeday.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/freekill.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/heal.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/killreason.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/refuse.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/Request/repeat.sp  
> /addons/sourcemod/translations/MyJailbreak.Request.phrases.txt  
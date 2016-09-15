maybe some missing. the wikipage for each plugin are uptodate

# Console Variables

* sm_warden_version - Shows the version of the SourceMod plugin MyJailbreak warden
* sm_warden_enable: 0 - disabled, 1 - enable the warden plugin. Default 1
* sm_warden_cmd: Set your custom chat command for become warden. no need for sm_ or ! . Default "simon" results in !simon /simon & sm_simon
* sm_warden_become: 0 - disabled, 1 - enable !w / !warden - player can choose to be warden. If disabled you should need sm_warden_choose_random 1. Default 1
* sm_warden_choose_random: 0 - disabled, 1 - enable pic random warden if there is still no warden after sm_warden_choose_time. Default 1
* sm_warden_choose_time: Time in seconds a random warden will picked when no warden was set. need sm_warden_choose_random 1. Default 20
* sm_warden_stay: 0 - disabled, 1 - warden will stay after round end. Default 1
* sm_warden_vote: 0 - disabled, 1 - enable player vote against warden. Default 1
* sm_warden_better_notifications: 0 - disabled , 1 - will use hint and center say for better notifications. Default 1
* sm_warden_icon_enable: 0 - disabled , 1 - enable the icon above the wardens head. Default 1
* sm_warden_icon: Path to the floating warden icon DONT TYPE .vmt or .vft. Default: "decals/MyJailbreak/warden"`
* sm_warden_noblock: 0 - disabled, 1 - enable setable noblock for warden. Default 1
* sm_warden_noblock_mode: 0 - collision only between CT & T , 1 - collision within a team. Default 1
* sm_warden_ff: 0 - disabled, 1 - enable warden switch friendly fire. Default 1
* sm_warden_extend: 0- disabled, 1- Allows the warden to extend the roundtime. Default 1
* sm_warden_extend_limit: How many time a warden can extend the round?. Default 2
* sm_warden_mute: 0 - disabled, 1 - Allow the warden to mute T-side player. Default 1
* sm_warden_mute_round: 0 - disabled, 1 - Allow the warden to mute a player until roundend. Default 1
* sm_warden_muteimmuntiy: Set flag for admin/vip mute immunity. No flag = immunity for all. so don't leave blank! Default a
* sm_warden_gunplant: 0 - disabled, 1 - enable Gun plant prevention. Default 1
* sm_warden_gunnodrop: 0 - disabled, 1 -  disallow gun dropping for ct. Default 0
* sm_warden_gunremove: 0 - disabled, 1 - remove planted guns. Default 1
* sm_warden_gunremove_time: Time in seconds to pick up gun again before. Default 5
* sm_warden_gunslap: 0 - disabled, 1 - Slap the CT for dropping a gun. Default 1
* sm_warden_gunslap_dmg: Amoung of HP losing on slap for dropping a gun. Default 10
* sm_warden_backstab: 0 - disabled, 1 - enable backstab protection for warden. Default 1
* sm_warden_backstab_number: How many time a warden get protected? 0 - alltime. Default 1
* sm_warden_backstab_flag: Set flag for admin/vip to get warden backstab protection. No flag = feature is available for all players! Default ""`
* sm_warden_handcuffs: 0 - disabled, 1 - enable  handcuffs. Default 1
* sm_warden_handcuffs_number: How many handcuffs a warden got? Default 2
* sm_warden_handcuffs_lr: 0 - disabled, 1 - free cuffed terrorists on LR. Default 1
* sm_warden_handcuffs_ct: 0 - disabled, 1 - Warden can also handcuff CTs. Default 1
* sm_warden_handcuffs_distance- How many meters distance from warden to handcuffed T to pick up?`
* sm_warden_handcuffs_paperclip_chance: Set the chance (1:x) a cuffed Terroris get a paperclip to free themself. Default 5
* sm_warden_handcuffs_unlock_chance: Set the chance (1:x) a cuffed Terroris who has a paperclip to free themself. Default 3
* sm_warden_handcuffs_unlock_mintime: Min. Time in seconds Ts need free themself with a paperclip. Default 15
* sm_warden_handcuffs_unlock_maxtime: Max. Time in seconds Ts need free themself with a paperclip. Default 35
* sm_warden_handcuffs_flag: Set flag for admin/vip must have to get access to paperclip. No flag = feature is available for all players! Default ""`
* sm_warden_overlays_cuffs: Path to the cuffs Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/cuffs"`
* sm_warden_random: 0 - disabled, 1 - enable kill a random t for warden. Default 1
* sm_warden_random_mode: 1 - all random / 2 - Thunder / 3 - Timebomb / 4 - Firebomb / 5 - NoKill (1,3,4 needs funcommands.smx enabled). Default 2
* sm_warden_bulletsparks: 0 - disabled, 1 - enable Warden bulletimpact sparks
* sm_warden_bulletsparks_flag: Set flag for admin/vip to get warden bulletimpact sparks. No flag = feature is available for all players! Default ""`
* sm_warden_marker: 0 - disabled, 1 - enable warden advanced markers. Default 1
* sm_warden_laser: 0 - disabled, 1 - enable warden Laser Pointer with +E. Default 1
* sm_warden_laser_flag: Set flag for admin/vip to get warden laser pointer. No flag = feature is available for all players! Default ""`
* sm_warden_painter: 0 - disabled, 1 - enable warden Painter with +E. Default 1
* sm_warden_painter_terror: 0 - disabled, 1 - allow warden to toggle Painter for Terrorist. Default 1
* sm_warden_painter_flag: Set flag for admin/vip to get warden painter access. No flag = feature is available for all players! Default ""`
* sm_warden_math: 0 - disabled, 1 - enable mathquiz for warden. Default 1
* sm_warden_math_min: What should be the minimum number for questions. Default 1
* sm_warden_math_max: What should be the maximum number for questions. Default 100
* sm_warden_math_mode: 0 - only addition & subtraction, 1 - addition, subtraction, multiplication & division. Default 1
* sm_warden_countdown: 0 - disabled, 1 - enable countdown for warden. Default 1
* sm_warden_countdown_overlays_enable - enable overlays for countdown
* sm_warden_countdown_overlays_start - Path to the start Overlay  DONT TYPE .vmt or .vft
* sm_warden_countdown_overlays_stop - Path to the stop Overlay DONT TYPE .vmt or .vft
* sm_warden_math_overlays_enable - enable overlays for math quiz
* sm_warden_math_overlays_stop - Path to the stop Overlay DONT TYPE .vmt or .vft
* sm_warden_model: 0 - disabled, 1 - enable warden model. Default 1
* sm_warden_model_path:Path to the model for zombies. Default "models/player/custom_player/legacy/security/security.mdl"`
* sm_warden_color_enable: 0 - disabled, 1 - enable colored warden. Default 1
* sm_warden_color_random: 0 - disabled, 1 - enable warden rainbow colored. Default 1
* sm_warden_color_red - What color to turn the warden into (set R, G and B values to 0 to disable). Default 0
* sm_warden_color_green - What color to turn the warden into (rGb): x - green value. Default 0
* sm_warden_color_blue - What color to turn the warden into (rgB): x - blue value. Default 255
* sm_warden_sounds_enable: 0 - disabled, 1 - Play a sound when a player become warden or warden leaves. Default 1
* sm_warden_sounds_warden - Path to the soundfile which should be played for a new warden. Default "music/MyJailbreak/warden.mp3"`
* sm_warden_sounds_unwarden - Path to the soundfile which should be played when there is no warden anymore. Default "music/MyJailbreak/unwarden.mp3"`
* sm_warden_countdown_sounds_enable - enable sounds for countdown
* sm_warden_countdown_sounds_start - Path to the soundfile which should be played for a start countdown.`
* sm_warden_countdown_sounds_stop - Path to the soundfile which should be played for stop countdown.`
* sm_warden_math_sounds_enable - enable sounds for math quiz
* sm_warden_math_sounds_stop - Path to the soundfile which should be played for stop countdown.`
* sm_warden_open_enable: 0 - disabled, 1 - warden can open/close cell doors. Default 1
* sm_warden_open_time_enable: 0 - disabled, 1 - cell doors will open automatic after sm_warden_open_time. Default 1
* sm_warden_open_time - Time in seconds for open doors on round start automaticly. Default 60
* sm_warden_open_time_warden: 0 - disabled, 1 - doors open automatic after sm_warden_open_time although there is a warden. needs sm_warden_open_time_enable 1. Default 1
* sm_warden_disarm - 0 - disabled, 1 - enable disarm weapon on shot the arms/hands
* sm_warden_disarm_mode - 1 - Only warden can disarm, 2 - All CT can disarm, 3 - Everyone can disarm (CT & T)`
* sm_warden_disarm_drop - 1 - weapon will drop, 2 - weapon  disappears
* sm_warden_roundtime_reminder - 0 - disabled, 1 - announce remaining round time in chat & hud 3min,2min,1min,30sec before roundend
* sm_warden_mark_rebel - 0 - disabled, 1 - enable allow warden to mark/unmark prisoner as rebel (hosties)`
* sm_warden_talkover - 0 - disabled, 1 - temporary mutes all client when the warden speaks
* sm_warden_talkover_team - 0 - mute prisoner & guards on talkover, 1 - only mute prisoners on talkover
* sm_warden_counter - 0 - disabled, 1 - Allow the warden count player in radius
* sm_warden_counter_radius - Radius in meter to count prisoners inside
* sm_warden_counter_mode - 1 - Show prisoner count in chat / 2 - Show prisoner count in HUD / 3 - Show prisoner count in chat & HUD / 4 - Show names in Menu / 5 - Show prisoner count in chat & show names in Menu / 6 - Show prisoner count in HUD & show names in Menu / 7 - Show prisoner count in chat & HUD & show names in Menu
* sm_warden_icon_ct_enable - 0 - disabled, 1 - enable the icon above the guards head
* sm_warden_icon_ct - Path to the guard icon DONT TYPE .vmt or .vft
* sm_warden_icon_t_enable - 0 - disabled, 1 - enable the icon above the prisoner head
* sm_warden_icon_t - Path to the prisoner icon DONT TYPE .vmt or .vft
* sm_request_enable: 0 - disabled, 1 - enable Request Plugin. Default 1
* sm_request_sounds_enable: 0 - disabled, 1 -  enable sounds. Default 1
* sm_refuse_enable: 0 - disabled, 1 - Enable Refuse. Default 1
* sm_capitulation_cmd: Set your custom chat command for Refuse. no need for sm_ or ! . Default "ref" results in !ref /ref & sm_ref
* sm_refuse_limit: Сount how many times you can use the command
* sm_refuse_time": Time after the player gets his normal colors back
* sm_refuse_flag: Set flag for VIP to get one more refuse. No flag = feature is available for all players! Default a
* sm_refuse_color_red: What color to turn the refusing Terror into (set R, G and B values to 255 to disable) (Rgb): x - red value
* sm_refuse_color_green: What color to turn the refusing Terror into (rGb): x - green value
* sm_refuse_color_blue: What color to turn the refusing Terror into (rgB): x - blue value
* sm_refuse_sound: Path to the soundfile which should be played for a refusing
* sm_capitulation_enable: 0 - disabled, 1 - Enable Capitulation. Default 1
* sm_capitulation_cmd: Set your custom chat command for capitulation. no need for sm_ or ! . Default "capi" results in !capi /capi & sm_capi
* sm_capitulation_timer: Time to decide to accept the capitulation
* sm_capitulation_rebel_timer: Time to give a rebel on not accepted capitulation his knife back
* sm_capitulation_color_red: What color to turn the capitulation Terror into (set R, G and B values to 255 to disable) (Rgb): x - red value
* sm_capitulation_color_green: What color to turn the capitulation Terror into (rGb): x - green value
* sm_capitulation_color_blue: What color to turn the capitulation Terror into (rgB): x - blue value
* sm_capitulation_sound: Path to the soundfile which should be played for a capitulation
* sm_heal_enable: 0 - disabled, 1 - Enable heal. Default 1
* sm_heal_cmd: Set your custom chat command for heal. no need for sm_ or ! . Default "cure" results in !cure /cure & sm_cure
* sm_heal_limit: Сount how many times you can use the command
* sm_heal_check: 0 - disabled, 1 - enable check if player is already full health
* sm_heal_flag: Set flag for VIP to get one more heal. No flag = feature is available for all players! Default a
* sm_heal_time: Time after the player gets his normal colors back
* sm_heal_color_red: What color to turn the heal Terror into (set R, G and B values to 255 to disable) (Rgb): x - red value
* sm_heal_color_green: What color to turn the heal Terror into (rGb): x - green value
* sm_heal_color_blue: What color to turn the heal Terror into (rgB): x - blue value
* sm_repeat_enable: 0 - disabled, 1 -  enable repeat
* sm_repeat_cmd: Set your custom chat command for Repeat. no need for sm_ or !. Default "rep" results in !rep /rep & sm_rep
* sm_repeat_flag: Set flag for VIP to get one more repeat. No flag = feature is available for all players! Default a
* sm_repeat_limit: Сount how many times you can use the command. Default 2
* sm_repeat_sound: Path to the soundfile which should be played for a repeat. Default "music/MyJailbreak/repeat.mp3"`
* sm_freekill_enable: 0 - disabled, 1 - Enable freekill report. Default 1
* sm_freekill_cmd: Set your custom chat command for freekill. no need for sm_ or !. Default "fk" results in !fk /fk & sm_fk
* sm_freekill_limit: Сount how many times you can report a freekill. Default 2
* sm_freekill_respawn: 0 - disabled, 1 - Allow the warden to respawn a Freekill victim. Default 1
* sm_freekill_respawn_cell: 0 - cells are still open on respawn, 1 - cells will close on respawn in cell. Default 1
* sm_freekill_kill: 0 - disabled, 1 - Allow the warden to Kill a Freekiller. Default 1
* sm_freekill_freeday: 0 - disabled, 1 - Allow the admin/warden to set a freeday next round as pardon. Default 1
* sm_freekill_swap: 0 - disabled, 1 - Allow the admin/warden to swap a freekiller to terrorist. Default 1
* sm_freekill_admin: 0 - disabled, 1 - Report will be send to admins - if there is no admin its send to warden. Default 1
* sm_freekill_flag: Set flag for admin/vip get reported freekills to decide. Default g
* sm_freekill_warden: 0 - disabled, 1 - Report will be send to Warden if there is no admin. Default 1
* sm_freekill_freeday_victim - Allow the warden to set a personal freeday next round as pardon for the victim
* sm_freekill_freeday_cmd - Set your custom chat command for give a freeday. no need for sm_ or !`
* sm_freekill_freeday_color_red - What color to turn the warden into (set R, G and B values to 255 to disable) (Rgb): x - red value
* sm_freekill_freeday_color_green - What color to turn the warden into (rGb): x - green value
* sm_freekill_freeday_color_blue - What color to turn the warden into (rgB): x - blue value
* sm_killreason_enable - CT can answer with a menu the kill reason
* sm_lastguard_enable: 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin
* sm_lastguard_cmd: Set your custom chat command for Last Guard Rule. no need for sm_ or !. Default "lg" results in !lg /lg & sm_lg
* sm_lastguard_ct: 0 - disabled, 1 - allow last CT to set Last Guard Rule
* sm_lastguard_vote: 0 - disabled, 1 - allow alive player to vote for Last Guard Rule
* sm_lastguard_auto: 0 - disabled, 1 - Last Guard Rule will start automatic if there is only 1 ct. Disables sm_lastguard_vote & sm_lastguard_ct
* sm_lastguard_freeze: Freeze all players the half of trucetime. Default 0
* sm_lastguard_hp: How many percent of the combined Terror Health the CT get? (3 terror alive with 100HP = 300HP / 50% = CT get 150HP: Default 50
* sm_lastguard_trucetime: Time in seconds players can't deal damage. Half of this time you are freezed. Default 10
* sm_lastguard_sounds_enable: 0 - disabled, 1 - enable sounds 
* sm_lastguard_sounds_start: Path to the soundfile which should be played for LGR beginn. "music/MyJailbreak/start.mp3"`
* sm_lastguard_sounds_beginn: Path to the soundfile which should be played for LGR anouncment. "music/MyJailbreak/lastct.mp3"`
* sm_lastguard_overlays_enable: 0 - disabled, 1 - enable overlays. Default 1
* sm_lastguard_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_lastguard_time - Time in minutes to end the last guard rule - 0 = keep original time
* sm_lastguard_time_per_T - Time in seconds to add to sm_lastguard_time per living terror - 0 = no extra time per t
* sm_lastguard_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_menu_version - Shows the version of the SourceMod plugin MyJailbreak - Menu
* sm_menu_enable: 0 - disabled, 1 - enable Jailbreak menu
* sm_menu_cmd: Set your custom chat command for Last Guard Rule. no need for sm_ or !. Default "panel" results in !panel /panel & sm_panel
* sm_menu_ct: 0 - disabled, 1 - enable Jailbreak menu for CT
* sm_menu_t: 0 - disabled, 1 - enable Jailbreak menu for Terrorists
* sm_menu_warden: disabled, 1 - enable Jailbreak menu for warden
* sm_menu_days: 0 - disabled, 1 - enable vote/set EventDays menu
* sm_menu_close: 0 - disabled, 1 - close menu after action
* sm_menu_start: 0 - disabled, 1 - open menu on every roundstart
* sm_menu_team: 0 - disabled, 1 - enable join team on menu
* sm_menu_flag - Set flag for admin/vip to start a voting & see admin menus. Default "g"`
* sm_menu_voteday_warden - 0 - disabled, 1 - allow warden to start a voting
* sm_menu_voteday_admin - 0 - disabled, 1 - allow admin/vip  to start a voting
* sm_menu_voteday_cooldown_day" - Rounds cooldown after a voting until voting can be start again
* sm_menu_voteday_cooldown_start - Rounds until voting can be start after mapchange.`
* sm_weapons_version - Shows the version of the SourceMod plugin MyJailbreak - Weapons
* sm_weapons_cmd: Set your custom chat command for weaponmenu. no need for sm_ or ! . Default "arms" results in !arms /arms & sm_arms
* sm_weapons_enable: 0 - disabled, 1 - enable weapons menu - you shouldn't touch these, cause events days will handle them
* sm_weapons_ct: 0 - disabled, 1 - enable weapons menu for CT - you shouldn't touch these, cause events days will handle them
* sm_weapons_t: 0 - disabled, 1 - enable weapons menu for T - you shouldn't touch these, cause events days will handle them
* sm_weapons_spawnmenu: disabled, 1 - enable autoopen weapon menu on spawn if enabled
* sm_weapons_awp: 0 - disabled, 1 - enable AWP in weapon menu
* sm_weapons_autosniper: 0 - disabled, 1 - enable scar20 & g3sg1 in menu
* sm_weapons_tagrenade: 0 - disabled, 1 - warden get a TA grenade with weapons
* sm_weapons_warden_healthshot: 0 - disabled, 1 - warden get a healthshot with weapons
* sm_weapons_jbmenu: 0 - disabled, 1 - enable autoopen the MyJailbreak menu after weapon given.`
* sm_playertag_version - Shows the version of the SourceMod plugin MyJailbreak - PlayerTags
* sm_playertag_enable: 0 - disabled, 1 - enable Player Tag
* sm_playertag_stats: 0 - disabled, 1 - enable PlayerTag in stats
* sm_playertag_chat: 0 - disabled, 1 - enable PlayerTag in chat
* sm_playertag_ownerflag: Set the flag for Owner. Default z
* sm_playertag_adminflag: Set the flag for Admin. Default d
* sm_playertag_vipflag: Set the flag for VIP. Default t
* sm_playertag_vip2flag: Set the flag for VIP2. Default a
* sm_playertag_overwrite: 0 - only show tags for warden, admin & vip (no overwrite for prisoner & guards) 1 - enable tags for Prisioner & guards,too. Default 1
* sm_ratio_cmd - Set your custom chat command for become guard. no need for sm_ or ! Default  "gua"`
* sm_ratio_T_per_CT - How many prisoners for each guard. Default 2
* sm_ratio_flag - 0 - disabled, 1 - enable VIPs moved to front of queue. Default 1
* sm_ratio_vipflag - Set the flag for VIP. Default "a"`
* sm_ratio_adsvip - 0 - disabled, 1 - enable adverstiment for 'VIPs moved to front of queue' when player types !quard. Default 1
* sm_ratio_join_mode - 0 - instandly join ct/queue, no confirmation / 1 - confirm rules / 2 - Qualification questions
* sm_ratio_questions - How many question a player have to answer before join ct/queue. need sm_ratio_join_mode 2
* sm_ratio_force_t 0 - disabled, 1 - force player on connect to join T side
* sm_ratio_disabled - Allow the admin to toggle 'ratio check & autoswap' on/off with !ratio
* sm_ratio_disbaled_announce - Announce in a chatmessage on every roundend when ratio is disabled
* sm_ratio_vip_bypass - Bypass Admin/VIP though agreement / question
* sm_hud_enable - 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin
* sm_myjb_shoot_buttons: 0 - disabled, 1 - allow player to trigger a map button by shooting it
* sm_myjb_beacon_radius - Sets the radius for the beacon's rings
* sm_myjb_beacon_width - Sets the thickness for the beacon's rings
* sm_myjb_beacon_CT_color_red - What color to turn the CT beacons into (set R, G and B values to 255 to disable) (Rgb): x - red value
* sm_myjb_beacon_CT_color_green - What color to turn the CT beacons into (rGb): x - green value
* sm_myjb_beacon_CT_color_blue - What color to turn the CT beacons into (rgB): x - blue value
* sm_myjb_beacon_T_color_red - What color to turn the T beacons  into (set R, G and B values to 255 to disable) (Rgb): x - red value
* sm_myjb_beacon_T_color_green - What color to turn the T beacons into (rGb): x - green value
* sm_myjb_beacon_T_color_blue - What color to turn the T beacons into (rgB): x - blue value
* sm_myjb_tag: 0 - disabled, 1 - Allow "MyJailbreak" to be added to your server tags. So player will find servers with MyJB faster. it dont touch youR sv_tags
* sm_myjb_log: 0 - disabled, 1 - Allow MyJailbreak to log events, freekills & eventdays in logs/MyJailbreak by day
* sm_war_version - Shows the version of the SourceMod plugin MyJailbreak - War
* sm_war_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "TDM" results in !TDM /TDM & sm_TDM
* sm_war_enable: 0 - disabled, 1 - enable the war plugin. Default 1
* sm_war_setw: 0 - disabled, 1 - allow warden to set next round war. Default 1
* sm_war_seta: 0 - disabled, 1 - allow Admin to set next round war round. Default 1
* sm_war_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_war_rounds: Rounds to play in a row
* sm_war_allow_lr - enable, Last Request on last round
* sm_war_vote: 0 - disabled, 1 - allow player to vote for war. Default 1
* sm_war_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_war_roundtime - Roundtime for a single war round in minutes. Default 5
* sm_war_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_war_freezetime- Time in seconds Ts are freezed. time to hide on map for CT (need sm_war_spawn: 0). Default 30
* sm_war_trucetime - Time in seconds after freezetime damage is disbaled. Default 30
* sm_war_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_war_cooldown_day - Rounds until event can be started again. Default 3
* sm_war_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_war_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_war_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_war_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_ffa_version - Shows the version of the SourceMod plugin MyJailbreak - FFA
* sm_ffa_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "DM" results in !DM /DM & sm_DM
* sm_ffa_enable: 0 - disabled, 1 - enable the ffa plugin. Default 1
* sm_ffa_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
* sm_ffa_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
* sm_ffa_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_ffa_rounds: Rounds to play in a row
* sm_ffa_allow_lr - enable, Last Request on last round
* sm_ffa_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
* sm_ffa_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons (need smartjaildoors). Default 0
* sm_ffa_roundtime - Roundtime for a single ffa round in minutes. Default 5
* sm_ffa_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_ffa_trucetime - Time in seconds after freezetime damage is disbaled. Default 30
* sm_ffa_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_ffa_cooldown_day - Rounds until event can be started again. Default 3
* sm_ffa_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_ffa_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_ffa_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_ffa_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_zombie_version - Shows the version of the SourceMod plugin MyJailbreak - Zombie
* sm_zombie_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "zd" results in !zd /zd & sm_zd
* sm_zombie_setw: 0 - disabled, 1 - allow warden to set next round zombie. Default 1
* sm_zombie_seta: 0 - disabled, 1 - allow Admin to set next round zombie round. Default 1
* sm_zombie_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_zombie_vote: 0 - disabled, 1 - allow player to vote for zombie. Default 1
* sm_zombie_enable: 0 - disabled, 1 - enable the zombie plugin. Default 1
* sm_zombie_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_zombie_rounds: Rounds to play in a row. Default 1
* sm_zombie_allow_lr - enable, Last Request on last round
* sm_zombie_roundtime - Roundtime for a single zombie round in minutes. Default 5
* sm_zombie_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_zombie_freezetime - Time in seconds Zombies freezed. Default 35
* sm_zombie_glow: 0 - disabled, 1 - enable Glow effect for humans", _, true,  0.0, true, 1.0);`
* sm_zombie_glow_mode: 1 - human contours with wallhack for zombies, 2 - human glow effect without wallhack for zombiessm_zombie_hp: HP the Zombies got on Spawn. Default 8500
* sm_zombie_human_hp: HP the Humans got on Spawn. Default 65
* sm_zombie_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_zombie_cooldown_day - Rounds until event can be started again. Default 3
* sm_zombie_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_zombie_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/zombie.mp3"`
* sm_zombie_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_zombie_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/zombie"`
* sm_zombie_model: Path to the model for zombies. Default "models/player/custom_player/zombie/revenant/revenant_v2.mdl"`
* sm_noscope_version - Shows the version of the SourceMod plugin MyJailbreak - noscope
* sm_noscope_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "scope" results in !scope /scope & sm_scope
* sm_noscope_enable: 0 - disabled, 1 - enable the noscope plugin. Default 1
* sm_noscope_setw: 0 - disabled, 1 - allow warden to set next round noscope. Default 1
* sm_noscope_seta: 0 - disabled, 1 - allow Admin to set next round noscope round. Default 1
* sm_noscope_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_noscope_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_noscope_vote: 0 - disabled, 1 - allow player to vote for noscope. Default 1
* sm_noscope_rounds: Rounds to play in a row. Default 1
* sm_noscope_allow_lr - enable, Last Request on last round
* sm_noscope_weapon: 1 - ssg08 / 2 - awp / 3 - scar20 / 4 - g3sg1. Default 1
* sm_noscope_random: 0 - disabled, 1 - get a random weapon (ssg08,awp,scar20,g3sg1) ignore: sm_noscope_weapon. Default 1
* sm_noscope_gravity: 0 - disabled, 1 - enable low Gravity for noscope. Default 1
* sm_noscope_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
* sm_noscope_roundtime - Roundtime for a single noscope round in minutes. Default 5
* sm_noscope_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_noscope_trucetime - Time in seconds damage is disbaled. Default 15
* sm_noscope_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_noscope_cooldown_day - Rounds until event can be started again. Default 3
* sm_noscope_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_noscope_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_noscope_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_noscope_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_hebattle_version - Shows the version of the SourceMod plugin MyJailbreak - hebattle
* sm_hebattle_enable: 0 - disabled, 1 - enable the hebattle plugin. Default 1
* sm_hebattle_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "he" results in !he /he & sm_he
* sm_hebattle_setw: 0 - disabled, 1 - allow warden to set next round HEbattle. Default 1
* sm_hebattle_seta: 0 - disabled, 1 - allow Admin to set next round HEbattle round. Default 1
* sm_hebattle_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_hebattle_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_hebattle_vote: 0 - disabled, 1 - allow player to vote for HEbattle. Default 1
* sm_hebattle_hp: HP a Player get on Spawn. Default 85
* sm_hebattle_rounds: Rounds to play in a row
* sm_hebattle_allow_lr - enable, Last Request on last round
* sm_hebattle_gravity: 0 - disabled, 1 - enable low Gravity for hebattle. Default 1
* sm_hebattle_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
* sm_hebattle_roundtime - Roundtime for a single hebattle round in minutes. Default 5
* sm_hebattle_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_hebattle_trucetime - Time in seconds damage is disbaled. Default 15
* sm_hebattle_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_hebattle_cooldown_day - Rounds until event can be started again. Default 3
* sm_hebattle_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_hebattle_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_hebattle_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_hebattle_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_catch_version - Shows the version of the SourceMod plugin MyJailbreak - catch
* sm_catch_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "cat" results in !cat /cat & sm_cat
* sm_catch_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
* sm_catch_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
* sm_catch_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_catch_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
* sm_catch_rounds: Rounds to play in a row
* sm_catch_enable: 0 - disabled, 1 - enable the catch plugin. Default 1
* sm_catch_sprint_enable: 0 - disabled, 1 - enable ShortSprint. Default 1
* sm_catch_sprint_button: 0 - disabled, 1 - enable +use button support. Default 1
* sm_catch_sprint_cooldown: Time in seconds the player must wait for the next sprint. Default 10
* sm_catch_sprint_speed: Ratio for how fast the player will sprint. Default 1.25
* sm_catch_sprint_time: Time in seconds the player will sprint. Default 3.5
* sm_catch_roundtime - Roundtime for a single catch round in minutes. Default 5
* sm_catch_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_catch_cooldown_day - Rounds until event can be started again. Default 3
* sm_catch_overlays_enable: 0 - disabled, 1 - enable freezed overlays. Default 1
* sm_catch_stayoverlay: 0 - overlays will removed after 3sec. , 1 - overlays will stay until unfreeze. Default 1
* sm_catch_overlayfreeze_path: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/freeze"`
* sm_catch_sounds_enable: 0 - disabled, 1 - enable un/-Freeze sounds. Default 1
* sm_catch_sounds_freeze: Path to the soundfile which should be played on freeze. Default "music/MyJailbreak/freeze.mp3"`
* sm_catch_sounds_unfreeze: Path to the soundfile which should be played on unfreeze. Default "music/MyJailbreak/unfreeze.mp3"`
* sm_hide_version - Shows the version of the SourceMod plugin MyJailbreak - hide
* sm_hide_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "seek" results in !seek /seek & sm_seek
* sm_hide_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
* sm_hide_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
* sm_hide_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_hide_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
* sm_hide_enable: 0 - disabled, 1 - enable the hide plugin. Default 1
* sm_hide_rounds: Rounds to play in a row
* sm_hide_roundtime - Roundtime for a single hide round in minutes. Default 5
* sm_hide_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_hide_hidetime - Time in seconds to hide. Default 30
* sm_hide_freezehider: 0 - disabled, 1 - enable freeze hider when hidetime gone. Default 1
* sm_hide_tagrenades: how many tagrenades a guard have? Default 3
* sm_hide_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_hide_cooldown_day - Rounds until event can be started again. Default 3
* sm_hide_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_hide_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_hide_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_hide_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_duckhunt_version - Shows the version of the SourceMod plugin MyJailbreak - duckhunt
* sm_duckhunt_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "duck" results in !duck /duck & sm_duck
* sm_duckhunt_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
* sm_duckhunt_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
* sm_duckhunt_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_duckhunt_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
* sm_duckhunt_enable: 0 - disabled, 1 - enable the duckhunt plugin. Default 1
* sm_duckhunt_rounds: Rounds to play in a row
* sm_duckhunt_allow_lr - enable, Last Request on last round
* sm_duckhunt_roundtime - Roundtime for a single duckhunt round in minutes. Default 5
* sm_duckhunt_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_duckhunt_trucetime - Time in seconds damage is disbaled. Default 15
* sm_duckhunt_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_duckhunt_cooldown_day - Rounds until event can be started again. Default 3
* sm_duckhunt_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_duckhunt_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_duckhunt_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_duckhunt_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_suicidebomber_version - Shows the version of the SourceMod plugin MyJailbreak - Suicide Bomber
* sm_suicidebomber_enable: 0 - disabled, 1 - enable the plugin. Default 1
* sm_suicidebomber_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "suicide" results in !suicide /suicide & sm_suicide
* sm_suicidebomber_setw: 0 - disabled, 1 - allow warden to set next round ffa. Default 1
* sm_suicidebomber_seta: 0 - disabled, 1 - allow Admin to set next round ffa round. Default 1
* sm_suicidebomber_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_suicidebomber_vote: 0 - disabled, 1 - allow player to vote for ffa. Default 1
* sm_suicidebomber_rounds: Rounds to play in a row
* sm_suicidebomber_key: 1 - Inspect(look) weapon / 2 - walk / 3 - Secondary Attack. Default 1
* sm_suicidebomber_standstill: 0 - disabled, 1 - standstill(cant move) on Activate bomb. Default 0
* sm_suicidebomber_bomb_radius: Radius for bomb damage. Default 200
* sm_suicidebomber_sprint_enable: 0 - disabled, 1 - enable ShortSprint. Default 1
* sm_suicidebomber_sprint_button: 0 - disabled, 1 - enable +use button support. Default 1
* sm_suicidebomber_sprint_cooldown: Time in seconds the player must wait for the next sprint. Default 10
* sm_suicidebomber_sprint_speed: Ratio for how fast the player will sprint. Default 1.25
* sm_suicidebomber_sprint_time: Time in seconds the player will sprint. Default 3.5
* sm_suicidebomber_roundtime - Roundtime for a single Suicide Bomber round in minutes. Default 5
* sm_suicidebomber_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_suicidebomber_hidetime - Time to hide. Default 20
* sm_suicidebomber_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_suicidebomber_cooldown_day - Rounds until event can be started again. Default 3
* sm_suicidebomber_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_suicidebomber_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_suicidebomber_sounds_suicidebomber - Path to the soundfile which should be played on activate bomb. Default "music/MyJailbreak/suicidebomber.mp3"`
* sm_suicidebomber_sounds_boom - Path to the soundfile which should be played on detonation. Default "music/MyJailbreak/boom.mp3"`
* sm_suicidebomber_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_suicidebomber_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_dealdamage_enable: 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin. Default 1
* sm_dealdamage_cmd: Set your custom chat command for Event voting. no need for sm_ or ! Default "dd" results in !dd /dd sm_dd
* sm_dealdamage_warden: 0 - disabled, 1 - allow warden to set dealdamage round. Default 1
* sm_dealdamage_admin: 0 - disabled, 1 - allow admin/vip to set dealdamage round. Default 1
* sm_dealdamage_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_dealdamage_vote: 0 - disabled, 1 - allow player to vote for dealdamage. Default 1
* sm_dealdamage_spawn: 0 - T teleport to CT spawn, 1 - cell doors auto open. Default 0
* sm_dealdamage_randomspawn: 0 - disabled, 1 - use random spawns on map (sm_dealdamage_spawn 1). Default 1
* sm_dealdamage_panel: 0 - disabled, 1 - enable show results on a panel. Default 1
* sm_dealdamage_chat: 0 - disabled, 1 - enable print results in chat. Default 1
* sm_dealdamage_console: 0 - disabled, 1 - enable print results in client console. Default 1
* sm_dealdamage_rounds: Rounds to play in a row. Default 2
* sm_dealdamage_roundtime: Round time in minutes for a single dealdamage round. Default 2
* sm_dealdamage_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_dealdamage_trucetime: Time in seconds players can't deal damage. Default 15
* sm_dealdamage_cooldown_day", "3", "Rounds cooldown after a event until event can be start again. Default 3
* sm_dealdamage_cooldown_start", "3", "Rounds until event can be start after mapchange. Default 3
* sm_dealdamage_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_dealdamage_sounds_start: Path to the soundfile which should be played for a start. Default "music/MyJailbreak/start.mp3"`
* sm_dealdamage_overlays_enable: 0 - disabled, 1 - enable overlays. Default 1
* sm_dealdamage_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_zeus_version - Shows the version of the SourceMod plugin MyJailbreak - zeus
* sm_zeus_enable: 0 - disabled, 1 - enable the zeus plugin. Default 1
* sm_zeus_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "taser" results in !taser /taser & sm_taser
* sm_zeus_setw: 0 - disabled, 1 - allow warden to set next round zeus. Default 1
* sm_zeus_seta: 0 - disabled, 1 - allow Admin to set next round zeus round. Default 1
* sm_zeus_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_zeus_vote: 0 - disabled, 1 - allow player to vote for zeus. Default 1
* sm_zeus_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_zeus_rounds: Rounds to play in a row
* sm_zeus_allow_lr - enable, Last Request on last round
* sm_zeus_roundtime - Roundtime for a single zeus round in minutes. Default 5
* sm_zeus_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_zeus_trucetime - Time in seconds damage is disbaled. Default 15
* sm_zeus_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_zeus_cooldown_day - Rounds until event can be started again. Default 3
* sm_zeus_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_zeus_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_zeus_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_zeus_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_drunk_version - Shows the version of the SourceMod plugin MyJailbreak - drunk
* sm_drunk_enable: 0 - disabled, 1 - enable the drunk plugin. Default 1
* sm_drunk_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "curse" results in !curse /curse & sm_curse
* sm_drunk_setw: 0 - disabled, 1 - allow warden to set next round drunk. Default 1
* sm_drunk_seta: 0 - disabled, 1 - allow Admin to set next round drunk round. Default 1
* sm_drunk_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_drunk_vote: 0 - disabled, 1 - allow player to vote for drunk. Default 1
* sm_drunk_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* `//sm_drunk_invert_x: 0 - disabled, 1 - enable invert movement on the x-axis (left & right). Default 1
* `//sm_drunk_invert_y: 0 - disabled, 1 - enable invert movement on the y-axis (forward & back). Default 1
* sm_drunk_wiggle: 0 - disabled, 1 - enable wiggle with the screen. Default 1
* sm_drunk_rounds: Rounds to play in a row
* sm_drunk_allow_lr - enable, Last Request on last round
* sm_drunk_roundtime - Roundtime for a single drunk round in minutes. Default 5
* sm_drunk_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_drunk_trucetime - Time in seconds damage is disbaled. Default 15
* sm_drunk_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_drunk_cooldown_day - Rounds until event can be started again. Default 3
* sm_drunk_overlays_enable: 0 - disabled, 1 - enable  overlays. Default 1
* sm_drunk_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_drunk_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_drunk_sounds_start: Path to the soundfile which should be played for a start. Default "music/MyJailbreak/drunk.mp3"`
* sm_knifefight_version - Shows the version of the SourceMod plugin MyJailbreak - knifefight
* sm_knifefight_enable: 0 - disabled, 1 - enable the knifefight plugin. Default 1
* sm_knifefight_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "knife" results in !knife /knife & sm_knife
* sm_knifefight_setw: 0 - disabled, 1 - allow warden to set next round knifefight. Default 1
* sm_knifefight_seta: 0 - disabled, 1 - allow Admin to set next round knifefight round. Default 1
* sm_knifefight_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_knifefight_vote: 0 - disabled, 1 - allow player to vote for knifefight. Default 1
* sm_knifefight_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_knifefight_thirdperson: 0 - disabled, 1 - enable thirdperson for knifefight. Default 1
* sm_knifefight_rounds: Rounds to play in a row
* sm_knifefight_allow_lr - enable, Last Request on last round
* sm_knifefight_gravity: 0 - disabled, 1 - enable low Gravity for knifefight. Default 1
* sm_knifefight_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
* sm_knifefight_iceskate: 0 - disabled, 1 - enable iceskate for knifefight. Default 1
* sm_knifefight_iceskate_value - Ratio iceskate (5.2 normal). Default 0.8
* sm_knifefight_roundtime - Roundtime for a single knifefight round in minutes. Default 5
* sm_knifefight_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_knifefight_trucetime - Time in seconds damage is disbaled. Default 15
* sm_knifefight_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_knifefight_cooldown_day - Rounds until event can be started again. Default 3
* sm_knifefight_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_knifefight_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/start.mp3"`
* sm_knifefight_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_knifefight_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_torch_version - Shows the version of the SourceMod plugin MyJailbreak - torch
* sm_torch_enable: 0 - disabled, 1 - enable the torch plugin. Default 1
* sm_torch_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "knife" results in !knife /knife & sm_knife
* sm_torch_setw: 0 - disabled, 1 - allow warden to set next round torch. Default 1
* sm_torch_seta: 0 - disabled, 1 - allow Admin to set next round torch round. Default 1
* sm_torch_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_torch_vote: 0 - disabled, 1 - allow player to vote for torch. Default 1
* sm_torch_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_torch_rounds: Rounds to play in a row
* sm_torch_roundtime - Roundtime for a single torch round in minutes. Default 5
* sm_torch_trucetime - Time in seconds damage is disbaled. Default 15
* sm_torch_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_torch_cooldown_day - Rounds until event can be started again. Default 3
* sm_torch_overlays_enable: 0 - disabled, 1 - enable  overlays. Default 1
* sm_torch_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_torch_trucetime: Time in seconds players can't deal damage. Default 10
* sm_torch_wallhack - 0 - disabled, 1 - enable wallhack for the torch to find enemeys
* sm_torch_stayoverlay: 0 - overlays will removed after 3sec. , 1 - overlays will stay until untorch. Default 1
* sm_torch_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_torch_sounds_start: Path to the soundfile which should be played for a start. Default "music/MyJailbreak/burn.mp3"`
* sm_torch_sounds_torch: Path to the soundfile which should be played on torch. Default "music/MyJailbreak/fire.mp3"`
* sm_torch_sounds_untorch: Path to the soundfile which should be played on untorch. Default "music/MyJailbreak/water.mp3"`
* sm_torch_sprint_enable: 0 - disabled, 1 - enable ShortSprint. Default 1
* sm_torch_sprint_button: 0 - disabled, 1 - enable +use button support. Default 1
* sm_torch_sprint_cooldown: Time in seconds the player must wait for the next sprint. Default 10
* sm_torch_sprint_speed: Ratio for how fast the player will sprint. Default 1.25
* sm_torch_sprint_time: Time in seconds the player will sprint. Default 3.0
* sm_cowboy_version - Shows the version of the SourceMod plugin MyJailbreak - cowboy
* sm_cowboy_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "scope" results in !scope /scope & sm_scope
* sm_cowboy_enable: 0 - disabled, 1 - enable the cowboy plugin. Default 1
* sm_cowboy_setw: 0 - disabled, 1 - allow warden to set next round cowboy. Default 1
* sm_cowboy_seta: 0 - disabled, 1 - allow Admin to set next round cowboy round. Default 1
* sm_cowboy_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_cowboy_spawn: 0 - teleport Ts to CT and freeze, 1 - open cell doors an get weapons. Default 0
* sm_cowboy_vote: 0 - disabled, 1 - allow player to vote for cowboy. Default 1
* sm_cowboy_rounds: Rounds to play in a row. Default 1
* sm_cowboy_allow_lr - enable, Last Request on last round
* sm_cowboy_weapon: 1 - Revolver / 2 - Dual Barettas. Default 1
* sm_cowboy_random: 0 - disabled, 1 - get a random weapon (revolver, duals) ignore: sm_cowboy_weapon. Default 1
* sm_cowboy_gravity: 0 - disabled, 1 - enable low Gravity for cowboy. Default 1
* sm_cowboy_gravity_value - Ratio for Gravity 1.0 earth 0.5 moon. Default 0.3
* sm_cowboy_roundtime - Roundtime for a single cowboy round in minutes. Default 5
* sm_cowboy_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)`
* sm_cowboy_trucetime - Time in seconds damage is disbaled. Default 15
* sm_cowboy_cooldown_start - Rounds until event can be start after mapchange. Default 3
* sm_cowboy_cooldown_day - Rounds until event can be started again. Default 3
* sm_cowboy_sounds_enable: 0 - disabled, 1 - enable sounds. Default 1
* sm_cowboy_sounds_bling: 0 - disabled, 1 - enable  bling hitsound sounds like tf2. Default 1
* sm_cowboy_sounds_start: Path to the soundfile which should be played on start. Default "music/MyJailbreak/Yeehaw.mp3"`
* sm_cowboy_overlays_enable: 0 - disabled, 1 - enable start overlay. Default 1
* sm_cowboy_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"`
* sm_freeday_version - Shows the version of the SourceMod plugin MyJailbreak - freeday
* sm_freeday_enable: 0 - disabled, 1 - enable the freeday plugin. Default 1
* sm_freeday_cmd: Set your custom chat command for Event voting. no need for sm_ or ! . Default "fd" results in !fd /fd & sm_fd
* sm_freeday_setw: 0 - disabled, 1 - allow warden to set next round freeday. Default 1
* sm_freeday_seta: 0 - disabled, 1 - allow Admin to set next round freeday round. Default 1
* sm_freeday_flag: Set flag for admin/vip to set this Event Day. Default g
* sm_freeday_vote: 0 - disabled, 1 - allow player to vote for freeday. Default 1
* sm_freeday_noct: 0 - disabled, 1 - auto freeday when there is no CT. Default 1
* sm_freeday_roundtime - Roundtime for a single freeday round in minutes (not on sm_freeday_noct). Default 5
* sm_freeday_firstround - auto freeday first round after mapstart. Default 1
* sm_freeday_damage: 0 - disabled, 1 - enable damage on freedays. Default 1
* sm_freeday_cooldown_day - Rounds until event can be started again. Default 0


# Admin Commands

* sm_sw / sm_setwarden - Allows the Admin to set a player to warden
* sm_rw / sm_removewarden - Allows the Admin to remove a player from warden
* sm_fw / sm_firewarden - Allows the Admin to remove a player from warden
* sm_rq / sm_removequeue - Allows the admin to remove player from queue to CT
* sm_endround - Allows admin to force end the round



# Commands

* sm_w / sm_warden - Allows the player taking the charge over prisoners
* sm_com / sm_commander - Allows the player taking the charge over prisoners
* sm_hg / sm_headguard - Allows the player taking the charge over prisoners
* sm_uw / sm_unwarden - Allows the player to retire from the position
* sm_uc / sm_uncommander - Allows the player to retire from the position
* sm_uhg / sm_unheadguard - Allows the player to retire from the position
* sm_vw / sm_votewarden / sm_vetowarden - Allows the player to vote to retire warden
* sm_open - Allows the warden to open the cell doors
* sm_close - Allows the warden to close the cell doors
* sm_sparks - Allows Warden to toggle on/off the wardens bullet sparks
* sm_laser - Allows the warden to toggle the wardens Laser pointer
* sm_extend - Allows the warden to extend the roundtime
* sm_painter - Allows the warden to toggle the wardens Painter
* sm_noblockn - Allows the warden to toggle no block 
* sm_setff - Allows player to see the state and the warden to toggle friendly fire
* sm_cdmenu - Allows the warden to open the Countdown Menu
* sm_cdstart - Allows the warden to start a START Countdown! (start after 10sec.) - start without menu
* sm_cdstop - Allows the warden to start a STOP Countdown! (stop after 20sec.) - start without menu
* sm_cdstartstop - Allows the warden to start a START/STOP Countdown! (start after 10sec./stop after 20sec.) - start without menu
* sm_cdcancel - Allows the warden to cancel a running Countdown disabled / bugged
* sm_killrandom - Allows the warden to kill a random T
* sm_math - Allows the warden to start a MathQuiz. Show player with first right Answer
* sm_wmute - Allows the warden to mute a terrorist
* sm_wunmute - Allows the warden to unmute a muted terrorist
* sm_markrebel - Allows Warden to mark/unmark prisoner as rebel
* sm_count - Allows Warden to count the prisoners in his radius
* sm_request - Open the request menu
* sm_refuse - Allows the warden start refusing time and Terrorist to refuse a game
* sm_capitulation - Allows a rebeling terrorist to request a capitulate
* sm_pardon - Allows a rebeling terrorist to request a capitulate
* sm_heal - Allows a Terrorist request healing
* sm_repeat - Allows a Terrorist request repeating last call
* sm_freekill - Allows a Terrorist report a freekill
* sm_givefreeday - Allows the Warden to give a freeday to a player
* sm_lastguard - Allows terrors to vote and last CT to set Last Guard Rule
* sm_menu / sm_menus - opens the menu depends on players team/rank
* sm_days / sm_eventdays - open a vote EventDays menu for player
* sm_setdays / sm_seteventdays - open a set EventDays menu for warden or admins
* sm_voteday / sm_votedays / sm_voteeventdays - opens/start the vote a eventday menu for all player
* sm_gun / sm_guns / sm_gunmenu - Open the weapon menu if enabled (in EventDays/for CT)`
* sm_weapon / sm_weapons / sm_weaponsmenu - Open the weapon menu if enabled (in EventDays/for CT)`
* sm_giveweapon - Open the weapon menu if enabled (in EventDays/for CT)`
* sm_guard - Allows the prisoners to queue to CT
* sm_viewqueue / sm_vq - Allows a player to show queue to CT.`
* sm_leavequeue / sm_lq - Allows a player to leave queue to CT.`
* sm_ratio - Allows the admin toggle the ratio check and player to see if ratio is enabled
* sm_hud - Allows player to toggle the hud display.`
* sm_war - Allows players to vote for a war
* sm_setwar - Allows the Admin or warden to set a war for next rounds
* sm_ffa - Allows players to vote for a FFA 
* sm_setffa - Allows the Admin or warden to set a ffa for next rounds
* sm_zombie - Allows players to vote for a Zombie 
* sm_setzombie - Allows the Admin or warden to set Zombie as next round
* sm_noscope - Allows players to vote for a noscope
* sm_setnoscope - Allows the Admin or warden to set noscope as next round
* sm_hebattle - Allows players to vote for a hebattle
* sm_sethebattle - Allows the Admin or warden to set hebattle as next round
* sm_catch - Allows players to vote for a catch 
* sm_setcatch - Allows the Admin or warden to set catch as next round
* sm_hide - Allows players to vote for a hide
* sm_sethide - Allows the Admin or warden to set hide as next round
* sm_duckhunt - Allows players to vote for a duckhunt
* sm_setduckhunt - Allows the Admin or warden to set duckhunt as next round
* sm_suicidebomber - Allows players to vote for a duckhunt
* sm_setsuicidebomber - Allows the Admin or warden to set Suicide Bomber as next round
* sm_sprint - Start sprinting!`
* sm_makeboom - Suicide with bomb
* sm_dealdamage - Allows players to vote for a dealdamage round
* sm_setdealdamage - Allows the Admin or warden to set dealdamage as next round
* sm_zeus - Allows players to vote for a zeus round
* sm_setzeus - Allows the Admin or warden to set zeus as next round
* sm_drunk - Allows players to vote for a drunk 
* sm_setdrunk - Allows the Admin or warden to set drunk as next round
* sm_knifefight - Allows players to vote for a knifefight 
* sm_setknifefight - Allows the Admin or warden to set knifefight as next round
* sm_torch - Allows players to vote for a torch 
* sm_settorch - Allows the Admin or warden to set torch as next round
* sm_cowboy - Allows players to vote for a cowboy
* sm_setcowboy - Allows the Admin or warden to set cowboy as next round
* sm_freeday - Allows players to vote for a freeday 
* sm_setfreeday - Allows the Admin or warden to set freeday as next round




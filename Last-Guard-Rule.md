This plugin allow to play the "Last Guard Rule".   
You can choose between automatic when there is only one CT alive, or T can start a voting on last CT alive or the last CT will set Last Guard Rule. When Last Guard Rule is set the CT get HP in balance of sum of HP of Terrors and all terrors become rebels.

**Commands**
```
sm_lastguard - Allows terrors to vote and last CT to set Last Guard Rule
   
set your own custom commands. take a look at "sm_lastguard_cmds"
```
**ConVars**
```
sm_lastguard_enable: 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin
sm_lastguard_cmds: - Set your custom chat command for Last Guard Rule(!lastguard (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default lg, lgr, lastguardrule
sm_lastguard_ct: 0 - disabled, 1 - allow last CT to set Last Guard Rule
sm_lastguard_vote: 0 - disabled, 1 - allow alive player to vote for Last Guard Rule
sm_lastguard_auto: 0 - disabled, 1 - Last Guard Rule will start automatic if there is only 1 ct. Disables sm_lastguard_vote & sm_lastguard_ct
sm_lastguard_freeze: Freeze all players the half of trucetime. Default 0
sm_lastguard_hp: How many percent of the combined Terror Health the CT get? (3 terror alive with 100HP = 300HP / 50% = CT get 150HP: Default 50
sm_lastguard_trucetime: Time in seconds players can't deal damage. Half of this time you are freezed. Default 10
sm_lastguard_sounds_enable: 0 - disabled, 1 - enable sounds 
sm_lastguard_sounds_start: Path to the soundfile which should be played for LGR beginn. "music/MyJailbreak/start.mp3"
sm_lastguard_sounds_beginn: Path to the soundfile which should be played for LGR anouncment. "music/MyJailbreak/lastct.mp3"
sm_lastguard_overlays_enable: 0 - disabled, 1 - enable overlays. Default 1
sm_lastguard_overlays_start: Path to the start Overlay DONT TYPE .vmt or .vft. Default "overlays/MyJailbreak/start"
sm_lastguard_time - Time in minutes to end the last guard rule - 0 = keep original time
sm_lastguard_time_per_T - Time in seconds to add to sm_lastguard_time per living terror - 0 = no extra time per t
sm_lastguard_beacon_time - Time in seconds until the beacon turned on (set to 0 to disable)
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/lastguard.smx  
> /addons/sourcemod/scripting/MyJailbreak/lastguard.sp  
> /addons/sourcemod/translation/MyJailbreak.LastGuard.phrases.txt  
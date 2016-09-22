Manage team ratios and a queue system for prisoners to join guard through. Allow admins to remove player from queue.
Supports priority queue to allow players with a certain flag to skip all players in the queue without that flag.  
If wanted the player has to accept a agreement or answer a some questions before join the queue.  
Force Player to join T on connect. Bypass for admins/VIPs.  
Can be used with CTBans to block joining queue/guard when CTBanned.

  
**Commands**

```
sm_guard - Allows the prisoners to queue to CT
sm_viewqueue - Allows a player to show queue to CT.
sm_leavequeue - Allows a player to leave queue to CT.
sm_ratio - Allows the admin toggle the ratio check and player to see if ratio is enabled
```
set your own custom command. take a look at "sm_ratio_cmds_FEATURENAME"

**AdminCommands // ADMFLAG_GENERIC**  
```
sm_removequeue- Allows the admin to remove player from queue to CT.
```

**ConVars**

```
sm_ratio_T_per_CT - How many prisoners for each guard. Default 2
sm_ratio_flag - 0 - disabled, 1 - enable VIPs moved to front of queue. Default 1
sm_ratio_vipflag - Set the flag for VIP. Default "a"
sm_ratio_adsvip - 0 - disabled, 1 - enable adverstiment for 'VIPs moved to front of queue' when player types !quard. Default 1
sm_ratio_balance_terror - 0 = Could result in unbalanced teams. 1 = Switch a random T, when nobody is in guardqueue to balance the teams.
sm_ratio_balance_guard - Mode to choose a guard to be switch to T on balance the teams. 1 = Last In First Out / 0 = Random Guard
sm_ratio_balance_warden - Prevent warden & deputy to be switch to T on balance the teams. Could result in unbalanced teams
sm_ratio_join_mode - 0 - instandly join ct/queue, no confirmation / 1 - confirm rules / 2 - Qualification questions
sm_ratio_questions - How many question a player have to answer before join ct/queue. need sm_ratio_join_mode 2
sm_ratio_stamm - 0 - disabled, how many stamm points a player need to join ct? (only if stamm is available)
sm_ratio_force_t 0 - disabled, 1 - force player on connect to join T side
sm_ratio_disabled - Allow the admin to toggle 'ratio check & autoswap' on/off with !ratio
sm_ratio_disbaled_announce - Announce in a chatmessage on every roundend when ratio is disabled
sm_ratio_vip_bypass - Bypass Admin/VIP though agreement / question

sm_ratio_cmds_guard - Set your custom chat command for become guard(!guard (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default g, ct, guards
sm_ratio_cmds_queue - Set your custom chat command for view guard queue (!viewqueue (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default vq, queue
sm_ratio_cmds_leave - Set your custom chat command for view leave queue (!leavequeue (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default lq, stay
sm_ratio_cmds_ratio - Set your custom chat command for view/toggle ratio (!ratio (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default balance
sm_ratio_cmds_remove - Set your custom chat command for admins to remove a player from guard queue (!removequeue (no 'sm_'/'!')(seperate with comma ', ')(max. 12 commands)) Default rq
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/ratio.smx  
> /addons/sourcemod/scripting/MyJailbreak/ratio.sp  
> /addons/sourcemod/translation/MyJailbreak.Ratio.phrases.txt  

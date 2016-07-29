Manage team ratios and a queue system for prisoners to join guard through. Allow admins to remove player from queue.
Supports priority queue to allow players with a certain flag to skip all players in the queue without that flag.
Can be used with CTBans to block joining queue/guard when CTBanned 

**Commands**

```
sm_guard - Allows the prisoners to queue to CT
sm_viewqueue / sm_vq - Allows a player to show queue to CT.
sm_leavequeue / sm_lq - Allows a player to leave queue to CT.
```
set your own custom command. take a look at "sm_warden_cmd"

**AdminCommands // ADMFLAG_GENERIC**  

**ConVars**

```
sm_ratio_cmd - Set your custom chat command for become guard. no need for sm_ or ! Default  "gua"
sm_ratio_T_per_CT - How many prisoners for each guard. Default 2
sm_ratio_flag - 0 - disabled, 1 - enable VIPs moved to front of queue. Default 1
sm_ratio_vipflag - Set the flag for VIP. Default "a"
sm_ratio_adsvip - 0 - disabled, 1 - enable adverstiment for 'VIPs moved to front of queue' when player types !quard. Default 1
sm_ratio_join_mode - 0 - instandly join ct/queue, no confirmation / 1 - confirm rules / 2 - Qualification questions
sm_ratio_questions - How many question a player have to answer before join ct/queue. need sm_ratio_join_mode 2

```

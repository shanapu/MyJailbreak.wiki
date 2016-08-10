
This plugins give players tags for team (T,CT) and "rank" (VIP/admin/warden) in stats &/or chat.  

**ConVars**

```
sm_playertag_version - Shows the version of the SourceMod plugin MyJailbreak - PlayerTags
sm_playertag_enable: 0 - disabled, 1 - enable Player Tag
sm_playertag_stats: 0 - disabled, 1 - enable PlayerTag in stats
sm_playertag_chat: 0 - disabled, 1 - enable PlayerTag in chat
sm_playertag_ownerflag: Set the flag for Owner. Default z
sm_playertag_adminflag: Set the flag for Admin. Default d
sm_playertag_vipflag: Set the flag for VIP. Default t
sm_playertag_vip2flag: Set the flag for VIP2. Default a
sm_playertag_overwrite: 0 - only show tags for warden, admin & vip (no overwrite for prisoner & guards) 1 - enable tags for Prisioner & guards,too. Default 1
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/playertag.smx  
> /addons/sourcemod/scripting/MyJailbreak/playertag.sp  
> /addons/sourcemod/translation/MyJailbreak.PlayerTag.phrases.txt  
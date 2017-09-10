
This plugins give players tags for team (T,CT) and "rank" (VIP/admin/warden) in stats &/or chat.  

**ConVars**

```
// 0 - disabled, 1 - enable this MyJailbreak SourceMod plugin
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_playertag_enable "1"

// 0 - disabled, 1 - enable PlayerTag in stats
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_playertag_stats "1"

// 0 - disabled, 1 - enable PlayerTag in chat
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_playertag_chat "1"

// Set the flag for Owner
// -
// Default: "z"
sm_playertag_ownerflag "z"

// Set the flag for CoOwner
// -
// Default: "r"
sm_playertag_coownerflag "r"

// Set the flag for Super Admin
// -
// Default: "s"
sm_playertag_superadminflag "s"

// Set the flag for admin
// -
// Default: "d"
sm_playertag_adminflag "d"

// Set the flag for VIP
// -
// Default: "t"
sm_playertag_vipflag "t"

// Set the flag for VIP2
// -
// Default: "a"
sm_playertag_vip2flag "a"

// 0 - only show tags for warden, deputy, admin & vip (no overwrite for prisionor & guards) 1 - enable tags for prisoner & guards, too
// -
// Default: "1"
// Minimum: "0.000000"
// Maximum: "1.000000"
sm_playertag_overwrite "1"
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/playertag.smx  
> /addons/sourcemod/scripting/MyJailbreak/playertag.sp  
> /addons/sourcemod/translation/MyJailbreak.PlayerTag.phrases.txt  
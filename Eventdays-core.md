This plugins is the "interface" between Eventdays. Need for cooldowns and disable other days on running Eventday. Handle config & natives for some modules

**ConVars**

```
sm_myjb_shoot_buttons: 0 - disabled, 1 - allow player to trigger a map button by shooting it
sm_myjb_beacon_radius - Sets the radius for the beacon's rings
sm_myjb_beacon_width - Sets the thickness for the beacon's rings
sm_myjb_beacon_CT_color_red - What color to turn the CT beacons into (set R, G and B values to 255 to disable) (Rgb): x - red value
sm_myjb_beacon_CT_color_green - What color to turn the CT beacons into (rGb): x - green value
sm_myjb_beacon_CT_color_blue - What color to turn the CT beacons into (rgB): x - blue value
sm_myjb_beacon_T_color_red - What color to turn the T beacons  into (set R, G and B values to 255 to disable) (Rgb): x - red value
sm_myjb_beacon_T_color_green - What color to turn the T beacons into (rGb): x - green value
sm_myjb_beacon_T_color_blue - What color to turn the T beacons into (rgB): x - blue value
sm_myjb_tag: 0 - disabled, 1 - Allow "MyJailbreak" to be added to your server tags. So player will find servers with MyJB faster. it dont touch youR sv_tags
sm_myjb_log: 0 - disabled, 1 - Allow MyJailbreak to log events, freekills & eventdays in logs/MyJailbreak by day
```

**Files**

> /addons/sourcemod/plugins/MyJailbreak/myjailbreak.smx  
> /addons/sourcemod/scripting/MyJailbreak/myjailbreak.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/fog.sp  
> /addons/sourcemod/scripting/MyJailbreak/Modules/beacon.sp  
> /addons/sourcemod/scripting/include/myjailbreak.inc  


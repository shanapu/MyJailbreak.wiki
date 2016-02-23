# WARDN

## Features

- Full Multilingual support
- Admin commands
- Forwards (more)
- Natives (one more)

## PlayerCommands

- sm_w / sm_warden / sm_c / sm_commander - Allows the player taking the charge over prisoners
- sm_uw / sm_unwarden / sm_uc / sm_uncommander - Allows the player to retire from the position

## AdminCommands

- sm_rw / sm_removewarden - Allows admins to remove the current warden if available.
- sm_sw / sm_setwarden - Allows admins to replace the current warden or set a new one.

## Cvars

- sm_warden_version: The version of the SourceMod plugin MyJailBreak - Warden"
- sm_warden_enable: 0 - disabled , 1 - enable warden
- sm_warden_nextround: 0 - disabled , 1 - enable warden stay on round end
- sm_wardencolor_enable: 0 - disabled , 1 - enable warden colored
- sm_warden_prefix: default: warden - Insert your prefix. shown in braces [warden]
- sm_warden_better_notifications: 0 - disabled , 1 - will use hint and center say for better notifications.
- sm_wardensounds_enable: 0 - disabled, 1 - enable Notification sound wen player becam or exit warden
- warden_sounds_path: "music/myjailbreak/warden.mp3" - Path to the sound which should be played for a new warden.
- warden_sounds_path2: "music/myjailbreak/unwarden.mp3" - Path to the sound which should be played when there is no warden anymore
- sm_wardenopen_enable: 0 - disabled, 1 - warden can open/close cells - need smartjaildoors!
- sm_wardenopen_time: "60" - Time in seconds for open doors on round start automaticly - need smartjaildoors!
- sm_wardenopen_time_enable: 0 - disabled, 1 - doors open automatic after sm_wardenopen_time - need smartjaildoors!
- sm_wardenopen_time_warden: 0 - if there is a warden only warden can open with !open , 1 - should doors open automatic after sm_wardenopen_time when there is a warden? needs sm_wardenopen_time_enable 1
- sm_warden_noblock: 0 - disabled , 1 - enable setable noblock for warden
- 

##natives:
```
#if defined _warden_included
  #endinput
#endif
#define _warden_included

/*********************************************************
 * Checks if any warden exist
 *
 * @true on match , false if not
 *********************************************************/
native warden_exist();

/*********************************************************
 * returns if client is warden
 *
 * @param client		The client to run the check on
 * @true on match, false if not		
 *********************************************************/
native warden_iswarden(client);

/*********************************************************
 * Set a client as warden
 *
 * @param client		The client to set as warden
 * @NoReturn
 *********************************************************/
native warden_set(client);

/*********************************************************
 * Removes the current warden if he exists
 *
 * @param client		The warden client to remove
 * @NoReturn	
 *********************************************************/
native warden_remove(client);

/*********************************************************
 * get the current warden if he exists
 *
 * @param client		The warden client to remove
 * @NoReturn	
 *********************************************************/
native warden_get(client);
```


##forwards:
```
Warden_OnWardenCreatedByUser

Warden_OnWardenCreatedByAdmin

warden_OnWardenCreated

Warden_OnWardenDisconnected

Warden_OnWardenDeath

Warden_OnWardenRemovedBySelf

Warden_OnWardenRemovedByAdmin

warden_OnWardenRemoved
```
# WARDN

## Features

- costum prefix
- Chat Voting for 3 War rounds
- Auto Jaildoors Opening
- Auto unwarden
- Set Team teleport to ct spawn and freeze or team spawn + weapons

- Multilingual support (one important part missing)
- Admin command


## PlayerCommands

- !war - Allows the player voting for a war

## AdminCommands

- sm_setwar - Allows admins to set next rounds to war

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


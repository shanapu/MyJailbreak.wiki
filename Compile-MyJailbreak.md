In this tutorial, I try so "noob-like" as I can, to show how to compile MyJailbreak plugins.

You need a windows PC & if you want to edit the plugins an editor like [SPEdit](https://forums.alliedmods.net/showthread.php?t=259917), [Sublime Text](https://www.sublimetext.com/3) or [Notepad++](https://notepad-plus-plus.org/).

1. Download the [sourcemod release for windows that runs on your server](https://www.sourcemod.net/downloads.php?branch=stable) to your PC (even when your server runs Linux. Your PC is windows)
1. Extract the .zip to a new folder. In this example `C:\myjb-sourcemod`
1. Download a [MyJailbreak release](https://github.com/shanapu/MyJailbreak/releases) to your PC
1. Open the .zip and copy the `\MyJailbreak-MyJB-x.x\addons` directory to your folder from step 2
1. Make your edits in the sourcefiles at `C:\myjb-sourcemod\addons\sourcemod\scripting\MyJailbreak` with your editor
1. Save your work
1. Go to `C:\myjb-sourcemod\addons\sourcemod\scripting` and execute (double-click) `compile-myjb.bat` 
1. A console window shows up and all MyJailbreak plugins will be compiled successively and moved to `C:\myjb-sourcemod\addons\sourcemod\plugins\MyJailbreak`. 
1. Go to `C:\myjb-sourcemod\addons\sourcemod\plugins\MyJailbreak` and upload the new *.smx-files to your servers MyJailbreak plugins folder `...\csgo\addons\sourcemod\plugins\MyJailbreak`  
1. Restart your server
  
1. Congratulations!

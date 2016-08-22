In this tutorial, I try so "noob-like" as I can, to show how to add a new menu item like `!shop` to the MyJailbreak menu.

You need a windows PC & an editor like [SPEdit](https://forums.alliedmods.net/showthread.php?t=259917), [Sublime Text](https://www.sublimetext.com/3) or [Notepad++](https://notepad-plus-plus.org/).

1. Download the [lastest stable sourcemod release for windows](https://www.sourcemod.net/downloads.php?branch=stable) to your PC (even when your server runs Linux. Your PC is windows)
1. Extract the .zip to a new folder. In this example `C:\myjb-sourcemod`
1. Download the [lastest stable MyJailbreak release](https://github.com/shanapu/MyJailbreak/releases) to your PC
1. Open the .zip and copy the `\MyJailbreak-MyJB-x.x\addons` directory to your folder from step 2
1. Go to `C:\myjb-sourcemod\addons\sourcemod\scripting\MyJailbreak` and open `menu.sp` in your editor
1. Search for the following line (Ctrl + F)
    * To add a warden item: `/* Warden PLACEHOLDER`
    * To add a deputy item: `/* Deputy PLACEHOLDER`
    * To add a CT item: `/* CT PLACEHOLDER`
    * To add a terror item: `/* TERROR PLACEHOLDER`
    * To add a admin item: `/* ADMIN PLACEHOLDER`
    * To add an all player item: `/* PLAYER PLACEHOLDER`
         * In this example we add an all player item `!shop`.
1. Remove the first line `/* PLAYER PLACEHOLDER` and the last line `*/`  
    before:  

    > 		/* PLAYER PLACEHOLDER
    > 		Format(menuinfo, sizeof(menuinfo), "%T", "menu_PLACEHOLDER", client);
    > 		mainmenu.AddItem("PLACEHOLDER", menuinfo);
    > 		*/

    after:  

    > 	  	
    > 		Format(menuinfo, sizeof(menuinfo), "%T", "menu_PLACEHOLDER", client);
    > 		mainmenu.AddItem("PLACEHOLDER", menuinfo);
    > 		  
1. Edit `menu_PLACEHOLDER` to your item. In our `!shop`-example we call it `menu_shop`
1. Edit `PLACEHOLDER` to your item. In our `!shop`-example we call it `shop`  
    before:  

    > 	  	
    > 		Format(menuinfo, sizeof(menuinfo), "%T", "menu_PLACEHOLDER", client);
    > 		mainmenu.AddItem("PLACEHOLDER", menuinfo);
    >  	
	
    after:
  
    > 	  	
    > 		Format(menuinfo, sizeof(menuinfo), "%T", "menu_shop", client);
    > 		mainmenu.AddItem("shop", menuinfo);
    > 		  
1. Search for the following line (Ctrl + F)
    * `/* Command PLACEHOLDER`
1. Remove the first line `/* Command PLACEHOLDER` and the last line `*/`  
    before:  

    > 		/* Command PLACEHOLDER
    > 		else if ( strcmp(info,"PLACEHOLDER") == 0 ) 
    > 		{
    > 			FakeClientCommand(client, "sm_YOURCOMMAND");
    > 		}
    > 		*/

    after:  

    > 		  
    > 		else if ( strcmp(info,"PLACEHOLDER") == 0 ) 
    > 		{
    > 			FakeClientCommand(client, "sm_YOURCOMMAND");
    > 		}
    > 		
	  
1. Edit `PLACEHOLDER` to your item your choose in step 10. In our `!shop`-example we used `shop`
1. Edit `sm_YOURCOMMAND` to your command. In our `!shop`-example we call it `sm_shop`  
    before:  

    > 		  
    > 		else if ( strcmp(info,"PLACEHOLDER") == 0 ) 
    > 		{
    > 			FakeClientCommand(client, "sm_YOURCOMMAND");
    > 		}
    > 	

    after:  

    > 		  
    > 		else if ( strcmp(info,"shop") == 0 ) 
    > 		{
    > 			FakeClientCommand(client, "sm_shop");
    > 		}
    > 	

1. Save the file `menu.sp`
1. Go to `C:\myjb-sourcemod\addons\sourcemod\translations` and open `MyJailbreak.Menu.phrases.txt` in your editor
1. Search for the following line (Ctrl + F)
    * `/* Translation PLACEHOLDER`
1. Remove the first line `/* Translation PLACEHOLDER` and the last line `*/`  
    before:  

    >     	/* Translation PLACEHOLDER
    >     	"menu_PLACEHOLDER"
    >     	{
    > 	        	"en"		"PLACEHOLDER Item"
    >     	}
    >     	*/

    after:  

    >     	  
    >     	"menu_PLACEHOLDER"
    >     	{
    >     	"en"		"PLACEHOLDER Item"
    >     	}
    >     	
	        
1. Edit `menu_PLACEHOLDER` to your item your choose in step 9. In our `!shop`-example we used `menu_shop`
1. Edit `PLACEHOLDER Item` to your item translation. In our `!shop`-example we call it `Open Shop`  
    before:  

    >     	
    >     	"menu_PLACEHOLDER"
    >     	{
    > 	        	"en"		"PLACEHOLDER Item"
    >     	}
    >     	

    after:  

    >     	
    >     	"menu_shop"
    >     	{
    >     		"en"		"Open Shop"
    >     	}
    >     	

1. Save the file `MyJailbreak.Menu.phrases.txt`
1. Go to `C:\myjb-sourcemod\addons\sourcemod\scripting` and execute (double-click) `compile-menu.bat` 
1. A console window shows up and if you done everything right it looks like:

    > C:\myjb-sourcemod\addons\sourcemod\scripting>spcomp MyJailbreak/menu.sp -o../plugins/MyJailbreak/menu.smx  
    > SourcePawn Compiler 1.8.x.xxxx  
    > Copyright (c) 1997-2006 ITB CompuPhase  
    > Copyright (c) 2004-2015 AlliedModders LLC  

    > Code size:            xxxxx bytes  
    > Data size:            xxxxx bytes  
    > Stack/heap size:      xxxxx bytes  
    > Total requirements:   xxxxx bytes  
   
    > C:\myjb-sourcemod\addons\sourcemod\scripting>pause  
    > . . . 

1. Go to `C:\myjb-sourcemod\addons\sourcemod\plugins\MyJailbreak` and upload the new `menu.smx` to your servers MyJailbreak plugins folder `...\csgo\addons\sourcemod\plugins\MyJailbreak`  
1. Go to `C:\myjb-sourcemod\addons\sourcemod\translations` and upload the edited `MyJailbreak.Menu.phrases.txt` to your servers translations folder `...\csgo\addons\sourcemod\translations`  
1. Restart your server
  
1. Congratulations!

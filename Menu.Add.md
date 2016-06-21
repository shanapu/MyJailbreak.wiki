***Add a Command to Menu***  
In this little Tutorial I try to explain noobielike how to add a new command like ```!shop``` in the Jailbreak Menu.

***i broke this tut... rewirte coming soon***

 [**1**] At first you should download the [newest sourcemod](http://www.sourcemod.net/downloads.php?branch=stable) and unzip it to a place where you want.  
[**2**] Download MyJailbreak and copy all files and folders from the ```/addons/sourcemod/scripting/``` directory to **your** ```*.*/addons/sourcemod/scripting/``` directory.  
[**3**] Open the sourcefile ```/addons/sourcemod/scripting/MyJailbreak/menu.sp``` with a good editor like [notepad++](https://notepad-plus-plus.org/), [sublime](https://www.sublimetext.com/3) or [SPedit](https://forums.alliedmods.net/showthread.php?t=259917)  
 [**4**] Search(Control+F) for the line:  
  + for warden menu ```/* Warden PLACEHOLDER```
  + for CT menu ```/* CT PLACEHOLDER```
  + for Terror menu ```/* TERROR PLACEHOLDER```
  * if you want add a command to more than one menu (CT menu & T menu) you must do steps 4.x - 7 with both.  
  
[**5**] Remove the first line and 4th line with ```*/``` so it looks like  
before:
```
				/* CT PLACEHOLDER     <-- REMOVE
				Format(menuinfo, sizeof(menuinfo), "%T", "menu_PLACEHOLDER", client);
				mainmenu.AddItem("PLACEHOLDER", menuinfo);
				*/     <-- REMOVE
```
after:
```
				
				Format(menuinfo, sizeof(menuinfo), "%T", "menu_PLACEHOLDER", client);
				mainmenu.AddItem("PLACEHOLD
				
```
[**6**] 
[**7**] 
[**8**] sorry i broke this... rewrite soon
[**9**] 
[**10**] 
[**11**] 
[**12**] 
[**13**] 
[**14**] 
[**15**] 
[**16**] 
[**17**] 
[**18**] 

[**6**] 
[**6**] 





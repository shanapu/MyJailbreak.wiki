* [MyJailbreak don't work for me](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#myjailbreak-dont-work-for-me)
* [I have this error: "..."](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#i-have-this-error)
* [I get kicked with reason: "Disconnect: Pure server: file..."](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#i-get-kicked-with-reason-disconnect-pure-server-file-gamematerialsoverlaysmyjailbreakxxx-does-not-match-the-servers-file)
* [Big red error boxes instead of player models](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#big-red-error-boxes-instead-of-player-models)
* [Black icons above players head](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#black-icons-above-players-head)
* [The config files are not getting generated](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#the-config-files-are-not-getting-generated)
* [How to disable kill reason menu after a guard kill a prisoner?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#how-to-disable-kill-reason-menu)
* [Prisoner can't hurt/kill each other on FFA events](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#prisoner-cant-hurtkill-each-other-on-ffa-events)
* [How could I add own menu items?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#how-could-i-add-own-menu-items)
* [How could I make my own overlays/icons?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#how-could-i-make-own-overlaysicons)
* [Where do I download the latest Sm_hosties (beta)?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#where-do-i-download-the-latest-sm_hosties-beta)
* [Warden & deputy has no hands?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#warden-has-no-hands)
* [How can I change the models of prisoners & guards?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#how-can-i-change-the-models-of-prisoners--guards)
* [The warden math quiz don't recognize the chat answer](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#the-warden-math-quiz-dont-recognise-the-chat-answer)
* [I want to help with MyJailbreak](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#i-want-to-help-with-myjailbreak)
* [I have a great idea that would fit in MyJailbreak](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#i-have-a-great-idea-that-would-fit-in-myjailbreak)
* [My problem / question is not listed](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#my-problem--question-is-not-listed)
* [What should I consider if I open a issue or post on forum?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#what-should-i-consider-if-i-open-a-issue-or-post-on-forum)
  
  
<br><br>
  
  
***
  
<br><br>


### MyJailbreak don't work for me
1. First check you have all [required plugins](https://github.com/shanapu/MyJailbreak/wiki/Installation#requires-plugins) in their latest versions installed correctly.
1. Check (twice) you done all steps from [install instruction](https://github.com/shanapu/MyJailbreak/wiki/Installation) correct.
1. Type `sm plugins list` in your **server console** (**NOT** client console) and look after plugins loaded or failed.
1. Go to your servers `.../csgo/addons/sourcemod/logs` directory and check your `error_YYYYmmDD.log` files.
1. Take a look to the remaining FAQ listings.
1. Read all [open issues](https://github.com/shanapu/MyJailbreak/issues) & take a look to [Alliedmodders forum](https://forums.alliedmods.net/showthread.php?t=283212) if the same problem was already posted there.

  
  
<br><br>
  
### I have this error: 
`[SM] Unable to load plugin "voiceannounce_ex.smx": Required extension "dhooks" file("dhooks.ext") not running`  
* You have not installed the [required plugin](https://github.com/shanapu/MyJailbreak/wiki/Installation#requires-plugins) [DHooks (Dynamic Hooks)](https://forums.alliedmods.net/showthread.php?t=180114) or the plugin has a problem to load.
  
  
<br>
  
`[SM] Failed to load plugin "MyJailbreak\warden.smx": unexpected error 23 in AskPluginLoad callback.` 
* Seems you have two warden plugins installed. Remove your old warden plugin and use only MyJailbreak Warden.
  
  
<br>
  
`[SM] Fatal error encountered parsing translation file "MyJailbreak.XXXXXXX.phrases.txt"`  
`[SM] Error (line 0, column 0): Stream failed to open`

* You haven't copied all necessary translation files to your .../addons/sourcemod/translation/ folder 
  
  
<br>
  

`[SM] Exception reported: Language phrase "xxxxx_xxxxxx" not found`  
* You have not installed MyJailbreak translations correctly. Recheck every single step of the installation guide.
  
<br>
  
  
`[SM] Unable to load plugin "MyJailbreak/XXX.smx": Native "warden_iswarden" was not found`  
* You have a problem with MyJailbreaks Warden plugin. Check the complete errorlog why warden couldn't load.
  
<br>
  
  
`[SM] Unable to load plugin "MyJailbreak/XXX.smx": Could not find required plugin "lastrequest"`  
* You have not installed the [required plugin](https://github.com/shanapu/MyJailbreak/wiki/Installation#requires-plugins) [SM Hosties v2](https://github.com/dataviruset/sm-hosties/) or the plugin has a problem to load.
  
<br>
  
  
`[SM] Exception reported: Invalid convar handle 0 (error 4): Blaming: MyJailbreak/warden.smx`   
or  
`[SM] Exception reported: Invalid convar handle 0 (error 4): Blaming: MyJailbreak/myjailbreak_teamgames.smx` 

* You have not installed the latest & required version of TeamGames which is 1.1.0.7.
  
  
  
<br><br>
  
### I get kicked with reason: "Disconnect: Pure server: file [GAME]\materials/overlays\myjailbreak\XXX does not match the server's file"
set `sv_pure 0` in your `server.cfg` or **much better: edit your "pure_server_whitelist.txt"**
take a look here: https://developer.valvesoftware.com/wiki/Pure_Servers  
Here is a sample [pure_server_whitelist.txt for MyJailbreak](https://gist.github.com/shanapu/c342c6e2e3ad105a15a203609d65165d#file-pure_server_whitelist-txt-L33-L47) 
  
  
<br><br>
  
### Big red error boxes instead of player models
Maybe you have a problem with your FastDL files.  
1. Check you have put all nessesary files to your game server([step 3](https://github.com/shanapu/MyJailbreak/wiki/Installation)) & FastDL server([step 4](https://github.com/shanapu/MyJailbreak/wiki/Installation)).  
2. Check when you connecting on server that all nessesary files get downloaded. After connection open console and look for something like:  `Downloading http://YourFastDL.tld/csgo/models/player/custom_player/legacy/security/security.mdl.bz2` 
`Download finished! `  
3. If download failed. Try your FastDL URL in a Browser. Files should be downloadable.  
4. If you inadvertently installed ["Random Player Models (CPS) (1.0.2) by Mitchell"](https://forums.alliedmods.net/showthread.php?p=2140485) together with [CustomPlayerSkins](https://forums.alliedmods.net/showthread.php?t=240703). You don't need it for MyJailbreak. Remove "Random Player Models (CPS) (1.0.2) by Mitchell".  


<br><br>
  
### Black icons above players head
You have a problem with your FastDL files.  
1. Check you have put all nessesary files to your game server([step 3](https://github.com/shanapu/MyJailbreak/wiki/Installation)) & FastDL server([step 4](https://github.com/shanapu/MyJailbreak/wiki/Installation)).  
2. Check when you connecting on server that all nessesary files get downloaded. After connection open console and look for something like:  `Downloading http://YourFastDL.tld/csgo/materials/decals/MyJailbreak/ct.vmt.bz2` `Downloading http://YourFastDL.tld/csgo/materials/decals/MyJailbreak/ct.vtf.bz2` 
`Download finished! `  
3. If download failed. Try your FastDL URL in a Browser. Files should be downloadable.  


<br><br>
  
### The config files are not getting generated
* You must do a full server restart. Only map changing isn't enough.
  

<br><br>
  
### Prisoner can't hurt/kill each other on FFA events
* I assume you use TeamGames by KissLick. Update to latest version which is 1.1.0.7
  
<br><br>
  
### How to disable kill reason menu?
* This is part of the [request plugin](https://github.com/shanapu/MyJailbreak/wiki/Request). cfg/MyJailbreak/Request.cfg 
```
// 0 - disabled, 1 - enable - CT can answer a menu with the kill reason
// -
// Default: "1"
sm_killreason_enable "1"
```
  
<br><br>
  

### How could I add own menu items?
* Until I finished a configurable menu, you have to edit the source(*.sp) and compile it to a plugin(*.smx).  
Here is a small tutorial [how to add a new menu item](https://github.com/shanapu/MyJailbreak/wiki/Add-Menu-Item).
  
<br><br>
  

### How could I make own overlays/icons?
* Here is a small tutorial [how to make custom overlays/icons](https://github.com/shanapu/MyJailbreak/wiki/Custom-Overlays).
  
<br><br>
  
  
### Where do I download the latest Sm_hosties (beta)?
* Go to [https://github.com/dataviruset/sm-hosties/](https://github.com/dataviruset/sm-hosties/).  
On the left side below the commits, change the branch to 'beta'.  
On the right side push the green button 'clone or download' and then 'Download ZIP' 
  
<br><br>
  
  
### Warden has no hands?
* yeah, valve broke something. 
here is a [temporary fix by franc1sco](https://forums.alliedmods.net/showpost.php?p=2525507&postcount=6)
  
<br><br>
  
  
### How can I change the models of prisoners & guards?
* Change the models of a team is not a part of MyJailbreak.   
~~Use this: [sm_skinchooser](https://forums.alliedmods.net/showthread.php?p=780243)~~

<details>
  <summary>User contribution for player models:</summary>

by [Black Man](https://steamcommunity.com/id/sNok3_Black/)

### How to add default player models to both Guardians and Prisoners:
As many people encountered this problem and many have tried to use Skinchooser, there is an **easier way to set default models which don't need Armfix by Franc1sco which also repairs the warden's hands bug.**
The plugin called [Player Models by Flags](https://forums.alliedmods.net/showthread.php?t=277637) is an easy plugin to use and to make it work with MyJailbreak: **I have removed the gun check which was in conflict with sm_hosties and the Prisoners didn't strip of a weapon in case they picked it up during the previous round.**
I want to mantion that I'm not the author of the plugin and I don't have any right upon it. All credits go to [boomix](https://forums.alliedmods.net/member.php?u=260232) because he made the whole plugin and I have just found the fix for MyJailbreak. Here the source code of the working plugin:
  
  ```c++
  #pragma semicolon 1

#define DEBUG

#include <sourcemod>
#include <sdktools>
#include <cstrike>
#include <sdkhooks>
#include <smlib>

char g_sConfigFile[PLATFORM_MAX_PATH];

char def_ct_model_path[PLATFORM_MAX_PATH];
char def_ct_arms_path[PLATFORM_MAX_PATH];
char def_t_model_path[PLATFORM_MAX_PATH];
char def_t_arms_path[PLATFORM_MAX_PATH];
bool g_bHasCustomModel[MAXPLAYERS + 1];

#define LoopAllPlayers(%1) for(int %1=1;%1<=MaxClients;++%1)\
if(IsClientInGame(%1))


public Plugin myinfo = 
{
	name = "Player models by flags",
	author = "boomix",
	description = "Player models by flags - edit for MyJailbreak",
	version = "1.2.MyJBedit",
	url = "http://google.lv"
};

public void OnPluginStart()
{
	BuildPath(Path_SM, g_sConfigFile, sizeof(g_sConfigFile), "configs/models/skins.txt");
	HookEvent("player_spawn", FMBF_PlayerSpawn, EventHookMode_Post);
}

public void OnClientPutInServer(int client)
{
	g_bHasCustomModel[client] = false;
}

public Action FMBF_PlayerSpawn(Handle event, const char[] name, bool dontBroadcast) 
{

	int client = GetClientOfUserId(GetEventInt(event, "userid"));
	g_bHasCustomModel[client] = false;
	
	KeyValues kv = CreateKeyValues("player_models");

	kv.ImportFromFile(g_sConfigFile);
 
	if (!kv.GotoFirstSubKey())
	{
		return Plugin_Handled;
	}
 
	char section_name[10], model_path[PLATFORM_MAX_PATH], arms_path[PLATFORM_MAX_PATH];

	do
	{
		//Importing stuff from keyvalues
		kv.GetSectionName(section_name, sizeof(section_name));
		kv.GetString("model_path", model_path, sizeof(model_path));
		kv.GetString("arms_path", arms_path, sizeof(arms_path));
		
		//--CT-- default model&arms
		if(StrEqual(section_name, "def-ct"))
		{
			def_ct_model_path = model_path;
			def_ct_arms_path = arms_path;
		}
		
		//--T-- default model&arms
		else if(StrEqual(section_name, "def-t"))
		{
			def_t_model_path = model_path;
			def_t_arms_path = arms_path;
		}
	
		//Getting flag and team
		char brake[2][30];
		ExplodeString(section_name, "-", brake, sizeof(brake), sizeof(brake[]));
		
		char charflag[30], charteam[30];
		charflag = brake[0];
		charteam = brake[1];
		
		FlagStringToInt(charflag, "a", ADMFLAG_RESERVATION);
		FlagStringToInt(charflag, "b", ADMFLAG_GENERIC);
		FlagStringToInt(charflag, "c", ADMFLAG_KICK);
		FlagStringToInt(charflag, "d", ADMFLAG_BAN);
		FlagStringToInt(charflag, "e", ADMFLAG_UNBAN);
		FlagStringToInt(charflag, "f", ADMFLAG_SLAY);
		FlagStringToInt(charflag, "g", ADMFLAG_CHANGEMAP);
		FlagStringToInt(charflag, "h", 128);
		FlagStringToInt(charflag, "i", ADMFLAG_CONFIG);
		FlagStringToInt(charflag, "j", ADMFLAG_CHAT);
		FlagStringToInt(charflag, "k", ADMFLAG_VOTE);
		FlagStringToInt(charflag, "l", ADMFLAG_PASSWORD);
		FlagStringToInt(charflag, "m", ADMFLAG_RCON);
		FlagStringToInt(charflag, "n", ADMFLAG_CHEATS);
		FlagStringToInt(charflag, "z", ADMFLAG_ROOT);
		FlagStringToInt(charflag, "o", ADMFLAG_CUSTOM1);
		FlagStringToInt(charflag, "p", ADMFLAG_CUSTOM2);
		FlagStringToInt(charflag, "q", ADMFLAG_CUSTOM3);
		FlagStringToInt(charflag, "r", ADMFLAG_CUSTOM4);
		FlagStringToInt(charflag, "s", ADMFLAG_CUSTOM5);
		FlagStringToInt(charflag, "t", ADMFLAG_CUSTOM6);
		
		int flags = StringToInt(charflag);
		
		if(Client_HasAdminFlags(client, flags))
		{
			int TeamToCheck;
			if(StrEqual(charteam, "t"))
				TeamToCheck = CS_TEAM_T;
			else if(StrEqual(charteam, "ct"))
				TeamToCheck = CS_TEAM_CT;
			
			if(GetClientTeam(client) == TeamToCheck)
			{
				SetPlayerModel(client, model_path);
				SetPlayerArms(client, arms_path);
				g_bHasCustomModel[client] = true;
			}
		}

	} while (kv.GotoNextKey());
 
	delete kv;
	
	//Set default models for players
	LoopAllPlayers(i)
	{
		if(!g_bHasCustomModel[client])
		{
			if (GetClientTeam(client) == CS_TEAM_CT)
			{
				SetPlayerModel(client, def_ct_model_path);
				SetPlayerArms(client, def_ct_arms_path);	
			}
			
			else if (GetClientTeam(client) == CS_TEAM_T)
			{
				SetPlayerModel(client, def_t_model_path);	
				SetPlayerArms(client, def_t_arms_path);	
			}
		}
	}
	
	
	return Plugin_Continue;


}

void FlagStringToInt(char StrToReplace[30], char flag[10], int ReplaceWith)
{
	char NewFlagValue[10];
	IntToString(ReplaceWith, NewFlagValue, sizeof(NewFlagValue));
	ReplaceString(StrToReplace, sizeof(StrToReplace), flag, NewFlagValue);
}

void SetPlayerModel(int client, char model_path[PLATFORM_MAX_PATH])
{
	
	if(!StrEqual(model_path, ""))
	{
		if(!IsModelPrecached(model_path))
			PrecacheModel(model_path);
		Entity_SetModel(client, model_path);
	}
	
}

void SetPlayerArms(int client, char arms_path[PLATFORM_MAX_PATH])
{
	if(!StrEqual(arms_path, ""))
	{
	
		//Set player arm model
		if(!IsModelPrecached(arms_path))
			PrecacheModel(arms_path);

		SetEntPropString(client, Prop_Send, "m_szArmsModel", arms_path);

	}
}
  ```
  
</details>
  
<br><br>
  
  
### The warden math quiz don't recognise the chat answer
* Check you have installed the [required plugin](https://github.com/shanapu/MyJailbreak/wiki/Installation#requires-plugins) [Chat Prozessor](https://forums.alliedmods.net/showthread.php?t=286913) or if plugin has a problem to load.
* Remember: If you using ["Zephyrus store"](https://github.com/dvarnai/store-plugin/). Player with message color will be ignored. Player should disable message color for this game.
  
  
<br><br>
  
### I want to help with MyJailbreak
* Thank you! I appreciate every help. 
If you want to help with translations you can go to [SourceMod Translator](http://translator.mitchdempsey.com/users/378/sourcemod_plugins)or send me the files/[a gist link](https://gist.github.com/) or make a pull request on github. 
If you want to support me at coding, [add me on steam](steamcommunity.com/id/shanapu) or comment to an issue / make an announce (so we don't make the work twice) and open a pull request.
When you open a pull request don't send it to master, send it **always** to the develop branch.
  
  
<br><br>
  
### I have a great idea that would fit in MyJailbreak
Im very happy about every input.
* You can [open a new issue](https://github.com/shanapu/MyJailbreak/issues) on github
* You can make a post at Alliedmodders forums [Myjailbreak Thread](https://forums.alliedmods.net/showthread.php?t=283212)
* You can send me a [private message](https://forums.alliedmods.net/private.php?do=newpm&u=259929) on Alliedmodders forums
* You can [add me on steam](steamcommunity.com/id/shanapu) (no 24/7 or instant support, just send me your request. I answer when I've got time.) 
* [What should I consider if I open a issue or post on forum?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#what-should-i-consider-if-i-open-a-issue-or-post-on-forum)
  
  
  <br><br>
  
  
### My problem / question is not listed
If your problem / question is not listed in this FAQ:
* Read all [open issues](https://github.com/shanapu/MyJailbreak/issues) & take a look to [Alliedmodders forum](https://forums.alliedmods.net/showthread.php?t=283212) if you request was already posted there.  
 
If **NOT**  

* You can [open a new issue](https://github.com/shanapu/MyJailbreak/issues) on github
* You can make a post at Alliedmodders forums [Myjailbreak Thread](https://forums.alliedmods.net/showthread.php?t=283212)
* You can send me a [private message](https://forums.alliedmods.net/private.php?do=newpm&u=259929) on Alliedmodders forums
* You can [add me on steam](https://steamcommunity.com/id/shanapu) (no 24/7 or instant support, just send me your request. I answer when I've got time.)
* [What should I consider if I open a issue or post on forum?](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions#what-should-i-consider-if-i-open-a-issue-or-post-on-forum)    
    
  <br><br>
    
### What should I consider if I open a issue or post on forum?
* Take a look to the [FAQ](https://github.com/shanapu/MyJailbreak/wiki/Frequently-Asked-Questions).
* Read all [issues](https://github.com/shanapu/MyJailbreak/issues) & take a look to [Alliedmodders forum](https://forums.alliedmods.net/showthread.php?t=283212) if your request was already posted there.  
* Use descriptive topic titles & descriptions.  `i have idea`, `need Help`, `Suggestion` or `don't work` isn't helpful & pleasant.
* Try to explain your request with **so many details as you can**. 
* **USE PROPER ENGLISH!**
* **Expound every single step to reproduce your train of thought. We're all no clairvoyant or mindreaders.**
* Explain like "I'm an idiot and never I played MyJailbreak before". 
* Maybe take a screenshot or make a beautiful picture with paint. 
* Provide so many infos as you can. Like your...
    * ...sourcemod & metamod version
    * ...MyJailbreak version
    * ...`sm plugins list` server console output
    * ...plugin configs (.cfg)
    * ...error logs from `.../csgo/addons/sourcemod/logs` directory
    * ...all other things that could **help us helping you**!
* **Please open one Issue on github per request/errors/problems. Split many requests/errors/problems to different Issues. Thanks!** 

# **If you are not capable to do this, I going to ignore you!**




In this tutorial, I try so "noob-like" as I can, to show how to make custom Overlays or icons. 

You need a windows PC, [VTFEdit](http://nemesis.thewavelength.net/index.php?p=41), an graphic editor like [Photoshop](www.adobe.com/Photoshop‎) or [GIMP](https://www.gimp.org/downloads/) (For this tutorial I presume you know how to use a graphic software) & an text editor like [SPEdit](https://forums.alliedmods.net/showthread.php?t=259917), [Sublime Text](https://www.sublimetext.com/3) or [Notepad++](https://notepad-plus-plus.org/).

1. Design a new image with your graphic editor with the following size:
    * Overlay: `1820px * 1024px` (optimal view at 16:9)
    * ![](http://shanapu.de/MyJailbreak/images/overlay1.jpg)
    * Icon: `64px * 64px`
1. If you designed a overlay squeeze it to a `1024px * 1024px` square. 
    * If you designed an Icon skip this step 2
    * ![](http://shanapu.de/MyJailbreak/images/overlay2.jpg) 
1. Save your image as a RGB/8bit *.png file. In this example as `overlay.png`
1. Open VTFEdit and press the Import Button ![](http://shanapu.de/MyJailbreak/images/import.png) or `Ctrl + I`
1. Import your custom image from step 3
1. A option windows pops up. I run good with these settings:
    * ![](http://shanapu.de/MyJailbreak/images/VTFEdit.jpg)
1. Press OK & check the following settings. I run good with these:
    * ![](http://shanapu.de/MyJailbreak/images/VTFEdit2.jpg)
1. Save as *.vtf file. In this example as `overlay.vtf`
1. Open your text editor and start a new file (Ctrl + N)
1. Copy & Paste the following to your new text file:
    * Overlays:

    >
    >    MonitorScreen"  
    >    {      
    >    "$basetexture" "overlays/MyJailbreak/OVERLAY_PLACEHOLDER"      
    >    "$translucent" 1      
    >    }      
    >    

    * Icons:

    >        
    >    "UnlitGeneric"    
    >    {    
    >    "$basetexture" "decals/MyJailbreak/ICON_PLACEHOLDER"    
    >    "$translucent" 1    
    >    }    
    >    

1. Edit `OVERLAY_PLACEHOLDER` or `ICON_PLACEHOLDER` to your filename you choose in step 8. Don't write the file extension`.vft`
   * example with `overlay.vtf`:

    >    
    >    "MonitorScreen"    
    >    {    
    >    "$basetexture" "overlays/MyJailbreak/overlay"    
    >    "$translucent" 1    
    >    }    
    >    

1. Save as *.vmt file with same name you choose in step 8. In this example as `overlay.vmt`
1. Upload the *.vtf & *.vmt file to following folder of your server & FastDL: 
    * Overlay: `...\csgo\materials\overlays\MyJailbreak`
    * Icon: `...\csgo\materials\decals\MyJailbreak`
1. Add your new overlay/icon to your cfg.

1. Congratulations!

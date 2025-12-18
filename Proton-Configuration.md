# Post Installation Instructions

Last updated 12-18-2025

Read this entire page very carefully and follow all steps. If you make a support request you should include the secret message found within this guide. If you do not, your request will be ignored.

## Prerequisites

**IMPORTANT: Before doing anything here, make sure you have launched Skyrim SE at least once to initialize the prefix.  Failure to do so will prevent dependencies from installing and Nolvus will not work!  If this doesn't work (you encounter issues installing from Nolvus Dashboard), you can try initializing it manually by entering the following into your terminal: `WINEPREFIX=/path/to/steamapps/compatdata/489830/pfx winetricks dotnet48 vcrun2022 -q`**

You will likely need two Proton Versions, 10-25 to install dependencies and 10-10 to actually run Nolvus after everything is configured and installed.  If you are unsure how to install different proton versions, ProtonUp-QT is a great way to easily manage this with a GUI.  Your first number is 8. Below are screenshots of ProtonUp-QT and how to install each version.



Step 1: Launch ProtonUp-QT

![alt](https://i.imgur.com/pAlFGkV.png)



Step 2: Select GE-Proton 10-25 in the dropdown menu.

![alt](https://i.imgur.com/tgVz9Ms.png)
---------
Step 3: Click "Install" and wait for it to finish.  Restart steam if necessary to ensure the proper prefix is available in your proton compatibility list.  After ensuring it is in the list (picture below), select it and move on to the next step.

![alt](https://i.imgur.com/HAFKY9l.png)
----------



## Proton prefix dependencies



### Required Software
First you will need to install dependencies to your Skyrim SE's proton prefix.  Make sure your proton prefix is set to 10-25 when you install the dependencies with the command below or you may encounter errors when launching Nolvus from MO2.
 
After you have set your Skyrim SE proton prefix to 10-25, you may proceed to install the dependencies.  To install the needed dependencies, run the following verbs on your Skyrim SE proton prefix like so

`protontricks 489830 dotnet48 vcrun2022 dxvk corefonts d3dcompiler_42 d3dcompiler_43 d3dcompiler_46 d3dcompiler_47 -q`

Wait for the terminal to finish processing everything, then move on to the next step. Your second number is 1.

### Drive Configuration

Once everything has finished installing, you need to add a new "drive" to your proton prefix.

If you want to use the GUI, go to your terminal and enter `protontricks 489830 --gui`.  Ignore all the warnings that pop up.  Then when it loads, click "Select the default wine prefix" and then OK. Then select "Run winecfg". This will bring up winecfg which will let you add drives graphically. Make sure to select X as the drive letter unless you want to edit ModOrganizer.ini to use a different drive letter.  Ensure that your path for the drive looks similar to the image below before clicking OK (it should point to the Nolvus folder that contains the subdirectory "Instances").

![alt](https://i.imgur.com/nM4XW9t.png)

Advanced users can do this from the command line by doing the following `ln -sf /full/path/to/Nolvus /path/to/steamapps/compatdata/489830/pfx/dosdevices/x:`

for example: `ln -sf ~/Library/Nolvus ~/.steam/steamapps/compatdata/489830/pfx/dosdevices/x:` 

**Where the "Nolvus" folder is the folder that contains "Instances", not the "Instances" folder itself**


### DXVK

**If you are experiencing issues with Complex Parallax or low textures on mountains, you need to do this**

Download the latest version of [dxvk](https://github.com/doitsujin/dxvk)

Take d3d11.dll from the x64 folder and place it in your STOCK GAME directory. Rename this file to dxvk.dll, do not delete or rename the original d3d11.dll

Then open enblocal.ini and make the following changes

```
[PROXY]
EnableProxyLibrary=true
InitProxyFunctions=true
ProxyLibrary=dxvk.dll

[GLOBAL]
LinuxVersion=true
```

### Nolvus Launcher

To install the Redirector automatically, in the Nolvus Dashboard you can click "Manage" on your instance, and then "Setup Steam Redirector".  If this does not work for you, you can manually install it from [here](https://github.com/sableeyed/NolvusDashboard/raw/refs/heads/main/Nolvus.Dashboard/Resources/NolvusLauncher.exe)

If manually installing, place the downloaded file in your STEAM INSTALL version of Skyrim (Not Nolvus STOCK GAME). Rename `SkyrimSELauncher.exe` to `SkyrimSELauncher.exe.bak` and rename `NolvusLauncher.exe` to `SkyrimSELauncher.exe`

Create a file in this same folder called `instancepath.txt` and in that file place the full path to Mod Organizer 2: `/full/path/to/Instances/Nolvus Ascension/MO2/ModOrganizer.exe`

Your final number is 3.

***NOTE: You cannot run the game through the desktop shortcut created by Nolvus Dashboard!  You must run the game through the Steam Redirector.  The shortcut is only for launching managing Mods/BodySlide/Nemesis without the need of Steam***


### Final Steps

Make sure you select the 10-10 proton for Skyrim SE in Steam before launching.  After you have done so, go ahead and run Skryim SE from steam.  Happy gaming!









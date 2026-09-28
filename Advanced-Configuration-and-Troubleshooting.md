![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/dev/Nolvus.Dashboard/Assets/background-nolvus-banner-orange.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Nolvus Advanced Guide

**Sections marked with OBSOLETE are no longer relevant as of dashboard version 3.8.11.4 - or if you have updated to using Fluorine Manager**

This page aims to bridge the gap between old documentation, answers in various discord servers, and "institutional knowledge"

Please provide feedback and make suggestions on what can be added or changed.

**For issues not listed here, please check the [FAQ](https://github.com/sableeyed/NolvusDashboard/wiki/Frequently-Asked-Questions)**

## Manual Proton Configuration - OBSOLETE

If the Proton Manager failed to install, you will need to configure your prefix manually. Some knowledge of the terminal and Linux filesystem layout is required.

First, ensure you are working with a clean slate by deleting the `489830` folder. This contains the Proton Prefix for Skyrim. This should be in the same directory as `steamapps/common`, but the full path will vary depending on your OS and if your game is installed on a different disk. For example, this is my path `/home/maddie/Library/SteamLibrary/steamapps/compatdata/489830`

Once you have deleted the `489830` folder, make sure you launch _vanilla_ Skyrim with one of the following Proton versions as the forced compatibility tool

- GE Proton 10.10
- GE Proton 10.25

After Skyrim has launched and you have exited, open a terminal and run the following command

```
PROTON_VERSION="GE-Proton10-25" protontricks 489830 dotnet48 vcrun2022 corefonts dxvk d3dcompiler_42 d3dcompiler_43 d3dcompiler_46 d3dcompiler_47 -q
```

Note that protontricks _should_ use the Proton runner that you set in Steam, GE Proton 10.25 is used in this example because it has been known to work.

## Proton Drive Configuration - OBSOLETE

Once you have finished installing the dependencies in the previous section, you will need to map a new "Drive". This is done to overcome the MAX_PATH limit and is what the Steam Redirector expects by default

* In terminal, enter `protontricks 489830 --gui`
* Ignore any warnings
* click "Select the default wine prefix"
* click "Run winecfg"

This bring up the wine configuration menu. Click on the "Drives" tab and click "Add..."

* Select X as the drive letter
* Give it the UNIX path to your Nolvus installation - by default this should be the folder that contains the "Instances" folder
* Then click "OK"

The "Nolvus" folder should be the folder that contains "Instances" and not "Instances" itself. If you do not do it this way, you will need to edit ModOrganizer.ini

Examples are shown below:

<img width="409" height="459" alt="image" src="https://github.com/user-attachments/assets/90969041-a2e4-41b0-990a-e874f8ef6886" />

<img width="1179" height="232" alt="image" src="https://github.com/user-attachments/assets/df67d25a-4138-4323-82d0-d4b0031e3b66" />

## DXVK/ENB

If you are experiencing issues with Complex Parallax or low resolution textures on mountains you will need to do this.

Download [dxvk 2.7.1](https://github.com/doitsujin/dxvk/releases#release-v2.7.1)

Note that at the time of writing, 2.7.1 was the latest version. It is unknown if newer versions work at this time.

Take d3d11.dll from the x64 folder and place it in your STOCK GAME directory. Rename this file to dxvk.dll, do not delete or rename the original d3d11.dll

Then add the following to enblocal.ini

```
[PROXY]
EnableProxyLibrary=true
InitProxyFunctions=true
ProxyLibrary=dxvk.dll

[GLOBAL]
LinuxVersion=true
```

## Nolvus Launcher - OBSOLETE

**This step is mandatory to be able to launch MO2 through steam, and therefore actually play Nolvus.**

To install the Redirector automatically, in the Nolvus Dashboard you can click "Manage" on your instance, and then "Setup Steam Redirector".  If this does not work for you, you can manually download it from [here](https://github.com/sableeyed/NolvusDashboard/raw/0cf8f4f86654911840b241cf07967a07f8729675/Nolvus.Dashboard/Resources/NolvusLauncher.exe)

If manually installing, place the downloaded file in your STEAM INSTALL version of Skyrim (Not Nolvus STOCK GAME). Rename `SkyrimSELauncher.exe` to `SkyrimSELauncher.exe.bak` and rename `NolvusLauncher.exe` to `SkyrimSELauncher.exe`

Create a file in this same folder called `instancepath.txt` and in that file place the full path to Mod Organizer 2: `/full/path/to/Instances/Nolvus Ascension/MO2/ModOrganizer.exe`


***NOTE: You cannot run the game through the desktop shortcut created by Nolvus Dashboard!  You must run the game through the Steam Redirector.  The shortcut is only for launching managing Mods/BodySlide/Nemesis without the need of Steam***

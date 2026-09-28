![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/dev/Nolvus.Dashboard/Assets/background-nolvus-banner-orange.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Nolvus User Guide

**ATTENTION - THIS PAGE IS PENDING A REWRITE. PLEASE IGNORE SECTIONS MARKED OBSOLETE IF YOU INSTALLED WITH A VERSION NEWER THAN 3.8.11.0**

This guide provides instructions for using Nolvus Linux to install, configure, and manage the Nolvus mod list on Linux.

Nolvus is NOT officially supported on Linux so do not ask the developers for help.

Please be aware that some knowledge about Linux is assumed and required for the installation. We are not here to teach you how to use your system. You should be aware of:

* What a Package Manager is
* What Package Manager your system uses
* How to install packages (NOT Flatpaks, avoid these when possible)
* A brief understanding of the Linux command line

Lastly, you should **_NEVER_** run the Nolvus Dashboard as root, nor should you run wine, winetricks, or protontricks as root.

## Prerequisites

### Step 0: Ensure you have all the necessary software installed through your package manager

* .NET Runtime 9
* Winetricks
* Protontricks
* Protonup-Qt or ProtonPlus*
* xrandr
* xorg-xwayland (if using Wayland, the name of this package is different for each Linux Distribution)

*These are acceptable to install as Flatpak.
```shell
# On CachyOS, run the following command
sudo pacman -S dotnet-runtime-9.0 winetricks protontricks xorg-xrandr xorg-xwayland --needed
# This command is different depending on your distribution, the above is just an example
```

Ensure winetricks and protontricks are up to date before continuing. Winetricks can be updated through the terminal with `sudo winetricks --self-update` if you are unsure.

### Step 1: Proton Prefix - OBSOLETE

**ATTENTION - NEW INSTALLS! IF YOU INSTALLED WITH 3.8.11.4 OR NEWER PLEASE GO HERE: [Fluorine Guide](https://github.com/sableeyed/NolvusDashboard/wiki/Migrating-to-Fluorine) FOR INSTRUCTIONS**

If you are starting from a fresh install (i.e., you have never installed Nolvus before), I highly recommend deleting the Proton folder for Skyrim before beginning.

The location of this folder depends on where Skyrim is installed. If you only have one disk, this is by default in `/home/username/.steam/steamapps/compatdata/489830`. Note that this path may be slightly different depending on if you are using Bazzite, Linux Mint, etc.

If it exists, delete `steamapps/compatdata/489830` - this is the Proton Prefix for Skyrim. If this folder doesn't exist because you have never launched Skyrim, that is fine.

Before you launch Skyrim, open the "Properties" page for it in Steam, and select the "Compatibility" tab. Force the use of a specific tool and choose something that is not Valve's Proton (Proton Experimental, Proton Hotfix, Proton 11, etc). Failure to do this step might cause issues later when trying to install .NET Framework for Mod Organizer 2.

Known working Proton versions are:
- GE Proton 10.10
- GE Proton 10.15
- GE Proton 10.25 - Previously recommended only for installing dependencies
- GE Proton 10.34
- Proton CachyOS SLR (10 or 11)

Example screenshot below. Specific versions of GE Proton and Proton CachyOS can be installed with ProtonPlus or Protonup-Qt, which are listed in Step 0 as requirements.

<img width="1269" height="907" alt="image" src="https://github.com/user-attachments/assets/9942c1d6-bda5-4ddc-8a92-86b2fddab146" />



### Step 2: Install Skyrim with AE Content

Similar to how Nolvus works on Windows, you should have installed Skyrim Special Edition through Steam and downloaded the Anniversary Edition (AE) content. To get the AE content, you will have to launch the game to the main menu and let it download everything for you. Do NOT alt-tab off the screen. Just wait patiently until the download is done.

Only the Steam version is supported. GOG and other versions are NOT supported.

### Step 3: Download the Linux Dashboard

Nolvus Linux is only available on Github, you should always use the [latest release](https://github.com/sableeyed/NolvusDashboard/releases/latest) unless instructed otherwise.

You should have a file named Binaries-{version}.tar.gz, this file can be extracted graphically with something like Ark, or through the command line.

```sh
# extract Nolvus binaries
tar xvzf Binaries-3.8.6.1.tar.gz
```

Either option will give you a folder named "Nolvus", you can place this anywhere you want - these are the Dashboard files and not the instance itself.

You can now launch the dashboard by double clicking `NolvusDashboard` or by running it through your terminal. $${\color{red}Your \space terminal \space must \space be \space in \space the \space same \space working \space directory \space as \space the \space "Nolvus" \space Folder.}$$ If you don't know what this means launch it by double clicking.

```sh
cd Nolvus
./NolvusDashboard
```

If nothing happens, you did not install .NET Runtime 9, so I recommend you do some research on how to install packages on your specific Linux distribution.


## Getting Started

### Step 1: Setting up your Dashboard

Select your Skyrim installation directory. This can be a copy and doesn't have to be your steam directory, however whatever you provide MUST be the latest Steam version with the AE content installed. At the time of writing, this is version 1.6.1170.

<img width="1283" height="654" alt="image" src="https://github.com/user-attachments/assets/e2cad0d3-6cbb-4a73-9e04-9c3cdb906b6d" />

### Step 2: Nexus Authentication

Click on the button that says "Nexus SSO Authentication", this should spawn a new browser window on the Nexus Mods login page. Enter your credentials, log in, and select the "Authorise" button on the Nolvus SSO Page as shown below.

<img width="1283" height="659" alt="image" src="https://github.com/user-attachments/assets/07841b57-6465-40e1-92ca-70e41c196101" />

If successful, there will be a green banner instructing you to click "Next" and the "Next" button will now be enabled.

### Step 3: Nolvus Authentication

Next you will need to authenticate with the Nolvus service - this is NOT your Nexus login. If you do not have an account you will need to [register](https://www.nolvus.net/account/register)

Once you have entered your username and password to Nolvus.net, click the "Next" button.

### Step 4: Mega Authentication

At this point you should be at the "Main Menu" where you select what version of Nolvus to install. Click on the Settings cog next to your username at the top right of the dashboard. Uncheck "Anonymous Connection" and enter your mega credentials and hit "Save". The dashboard will report if it is successful. Afterwards you can press the "Back" button.

This part is highly recommended as using an anonymous connection (the default) may cause files hosted on Mega.nz to fail. If you do not have an account, [register](https://mega.nz/register) one.


<img width="614" height="681" alt="image" src="https://github.com/user-attachments/assets/e08d0510-922c-4c95-80a0-ddbcb782ec2e" />


### Step 5: Pick your Instance and install

Before you begin installing, I highly recommend downloading [ENB](http://enbdev.com/mod_tesskyrimse_v0347.htm) and manually placing the zip file in "Cache/Downloads". At the time of Writing, Nolvus v5 and v6 use v0.347 as a base, and patch it from there.

From here everything is very simple, pick if you want to install Ascension (v5) or Awakening (v6), select your Instance and Archive directories - these can be changed but they will default to the Instances folder inside your Dashboard - and then follow the GUI to pick your preferred options for your instance.

If Resolution/Downscaled Resolution does not work correctly then you have not installed xrandr and/or you are missing xwayland!!

Choose how you would like to manage your errors and begin the installation.

If the dashboard ever appears to have frozen, simply restart the program and it will resume from where it left off. If it appears frozen at Lodgen/DyndoLOD - IT IS NOT. Let it finish!


## Post Installation - OBSOLETE

### Prepare your Proton Prefix - OBSOLETE

Please refer to [Step 1](https://github.com/sableeyed/NolvusDashboard/wiki/User-Guide#step-1-proton-prefix) of this guide and ensure you have met the requirements.

### Install Launcher and Dependencies - OBSOLETE

If you have done the above correctly you may now click "Manage" on your Nolvus Instance to open additional options as shown in the picture below.

<img width="825" height="587" alt="image" src="https://github.com/user-attachments/assets/4e711e7b-0a88-4f8a-8482-7915a80ca036" />


### Additional Options - OBSOLETE

- Proton Manager
  * Attempts to automatically configure your Proton Prefix so the terminal is not needed
  * At the time of writing, this has only been tested on Arch Linux and it's derivatives
  * If any error code is thrown you will need to MANUALLY configure your prefix
- Steam Redirector
  * Attempts to automatically install the Nolvus Launcher so launching Skyrim instead launches ModOrganizer 2
  * If any errors occur you will need to configure this MANUALLY
  * Currently expects a specific path layout: `/path/to/Instances/Nolvus Awakening/MO2/ModOrganizer.exe`
- Create MO2 Prefix
   * Only needed if you want to use MO2 outside of Steam
   * Launching MO2 outside of Steam is useful if you want to add mods
- Add Desktop Shortcut
   * Only needed if you created the MO2 Prefix
   * You cannot launch Nolvus this way, it is just so you can manage MO2 without running the Dashboard

## Proton Manager - OBSOLETE

The Proton Manager attempts to automatically configure your Proton Prefix for you. If it does not work you will need to do so manually by following the [Prefix Configuration Guide](https://github.com/sableeyed/NolvusDashboard/wiki/Advanced-Configuration-and-Troubleshooting#manual-proton-configuration).

There are only 3 options to this

- Proton Runner - The version of Proton used for configuration
- Manual Proton Path - Only enabled if Proton Runners were not automatically detected
- Prefix Directory - Should auto detect Skyrim's Proton Prefix. If the Browse button is grayed out, then it was successful. Otherwise you will need to browse for it manually

<img width="1511" height="745" alt="image" src="https://github.com/user-attachments/assets/d4a41b43-3f79-4b45-be82-4b9d86232233" />


Once everything is to your liking, you can click "Next" (not shown). If the orange bar at the top of the dashboard is full and no error occurred, then the installation was successful.


## Finalizing - OBSOLETE

Assuming everything above worked correctly, set the Proton version for Skyrim in Steam to GE-Proton 10.10 - a known working version.

Other versions that have been reported to work with Nolvus are:
- GE Proton 10.15
- GE Proton 10.34
- Proton CachyOS SLR 20260102 v3 (based on Proton 10)
- Proton CachyOS SLR 20260602 v3 (based on Proton 11)

To gain additional performance you can add these launch options to Steam - not required by any means:

```
DXVK_CONFIG="dxgi.maxFrameLatency = 1; dxgi.syncInterval = 0; d3d11.maxTessFactor = 8; dxvk.tearFree = False" PROTON_LOG=0 PULSE_LATENCY_MSEC=60 MANGOHUD=0 PROTON_ENABLE_NVAPI=1 PROTON_DLSS_UPGRADE=1 PROTON_FSR4_UPGRADE=1 PROTON_FSR4_RDNA3_UPGRADE=1 PROTON_USE_NTSYNC=1 PROTON_ENABLE_WAYLAND=1 PROTON_DLSS_INDICATOR=0 PROTON_DXVK_GPLASYNC=1 DXVK_ASYNC=1 %command%
```

## Troubleshooting and FAQ
Ran into trouble?

Check out the [Frequently Asked Questions](https://github.com/sableeyed/NolvusDashboard/wiki/Frequently-Asked-Questions) and [Advanced Configuration/Troubleshooting Guide](https://github.com/sableeyed/NolvusDashboard/wiki/Advanced-Configuration-and-Troubleshooting)


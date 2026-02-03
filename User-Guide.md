![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/main/Nolvus.Dashboard/Assets/background-nolvus-banner.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Nolvus User Guide

This guide provides instructions for using Nolvus Linux to install, configure, and manage the Nolvus mod list on Linux.

Nolvus is NOT officially supported on Linux so do not ask the developers for help.

Please be aware that some knowledge about Linux is assumed and required for the installation. We are not here to teach you how to use your system. You should be aware of:

* What a Package Manager is
* What Package Manager your system uses
* How to install packages (NOT Flatpaks, avoid these when possible)
* A brief understanding of the Linux command line

## Prerequisites

### Step 1: Install Skyrim with AE Content

Similar to how Nolvus works on Windows, you should have installed Skyrim Special Edition through Steam and downloaded the Anniversary Edition (AE) content. To get the AE content, you will have to launch the game to the main menu and let it download everything for you. Do NOT alt-tab off the screen. Just wait patiently until the download is done.

Only the Steam version is supported. GOG and other versions are NOT supported.

### Step 2: Ensure you have all the necessary software installed through your package manager

* .NET Runtime 9
* Winetricks
* Protontricks
* Protonup-Qt*
* xrandr
* xorg-xwayland (if using Wayland)

*protonup-qt is acceptable to install as a flatpak. You can find it on your distribution/Desktop Environment's store app.

### Step 3: Download the Linux Dashboard

Nolvus Linux is only available on Github, you should always use the [latest release](https://github.com/sableeyed/NolvusDashboard/releases/latest) unless instructed otherwise.

You should have a file named Binaries-{version}.tar.gz, this file can be extracted graphically with something like Ark, or through the command line.

```sh
# extract Nolvus binaries
tar xvzf Binaries-3.8.6.1.tar.gz
```

Either option will give you a folder named "Nolvus", you can place this anywhere you want - these are the Dashboard files and not the instance itself.

You can now launch the dashboard by double clicking `NolvusDashboard` or by running it through your terminal (your terminal must be in the same working directory as the "Nolvus" Folder. If you don't know what this means launch it by double clicking.

```sh
cd Nolvus
./NolvusDashboard
```

If nothing happens, you did not install .NET Runtime 9, so I recommend you do some research on how to install packages on your specific Linux distribution.




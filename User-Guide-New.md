![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/main/Nolvus.Dashboard/Assets/background-nolvus-banner.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Nolvus User Guide

This guide provides instructions for using the Nolvus Linux dashboard to install, configure, and manage the Nolvus mod list on Linux.

Nolvus is NOT officially supported on Linux, so do not ask the developers for help.

Please be aware that some knowledge about Linux is assumed and required for the installation. We are not here to teach you how to use Linux. You should have a basic understanding of the following:

- What a Package Manager is
- What Package Manager your system uses
- How to install packages
- A brief understanding of the Linux command line

Lastly, you should NEVER run the Nolvus Dashboard as root (or with sudo), nor should you run wine, winetricks, or protontricks this way as well.

## Prerequisites

### Step 0: Ensure you have all the necessary software installed through your package manager

- .NET Runtime 9
- ProtonPlus or ProtonUp-Qt
- xrandr
- xorg-xwayland
- winetricks
- protontricks

Note: Bazzite and SteamOS are immutable and thus installing packages is vastly different than a traditional system. These distributions are not recommended and you will not receive support for them, though they may be capable of running Nolvus.

```bash
# On CachyOS, run the following command
sudo pacman -S dotnet-runtime-9.0 wintricks protontricks xorg-xrandr xorg-xyland --needed
# This command is different depending on your distribution, the above is just an example
```

### Step 1: Install Skyrim with AE Content

Similar to how Nolvus works on Windows, you should have installed Skyrim Special Edition through Steam and downloaded the Anniversary Edition (AE) content. To get the AE content, you will have to launch vanilla Skyrim to the main menu and let it download everything for you. Do NOT alt-tab off the screen. Wait patiently until the download is done.

Only the Steam version is supported. GOG or other versions are NOT supported.

### Step 2: Download the Linux Dashboard

Nolvus Linux is only available on Github, you should always use the [latest version](https://github.com/sableeyed/NolvusDashboard/releases/latest) unless instructed otherwise.

You should have a file named `Binaries-{version}.tar.gz`, this file can be extracted graphically with an Archive Manager like Ark. Extract the contained `Nolvus` folder to a location of your choosing.

You can launch the dashboard by double clicking `NolvusDashboard`, or by running it through terminal.

If nothing happens, you did not install .NET Runtime 9.

## Getting Started

### Step 1: Setting up your Dashboard

Select your Skyrim installation directory. This can be a copy and doesn't have to be your Steam directory, however the path you provide MUST be the latest Steam version with the AE content installed.

(picture)

### Step 2: Nexus Authentication

Click on the button that says "Nexus SSO Authentication", this should spawn a new browser window on the Nexus Mods login page. Enter your credentials, log in, and select the "Authorise" button on the Nolvus SSO Page as shown below.

(picture)

If successful, there will be a green banner instructing you to click "Next" and the "Next" button will now be enabled.

(picture?)

### Step 3: Nolvus Authentication

Next you will need to authenticate with the Nolvus service - this is NOT your Nexus login. If you do not have an account you will need to [register](https://www.nolvus.net/account/register).

Once you have entered your username and password to Nolvus.net, click the "Next" button.

### Step 4: Mega Authentication - Optional but Recommended

At this point you should be at the "Main Menu" where you select what version of Nolvus to install. Click on the Settings cog next to your username at the top right of the dashboard. Uncheck "Anonymous Connection" and enter your mega credentials and hit "Save". The dashboard will report if it is successful. Afterwards you can press the "Back" button.

This part is highly recommended as using an anonymous connection (the default) may cause files hosted on Mega.nz to fail. If you do not have an account, [register](https://mega.nz/register) one.

(picture)

### Step 5: Pick your Instance and install

From here everything is very simple, pick if you want to install Ascension (v5) or Awakening (v6), select your Instance and Archive directories - these can be changed but they will default to the Instances folder inside your Dashboard - and then follow the GUI to pick your preferred options for your instance.

If Resolution/Downscaled Resolution does not work correctly then you have not installed xrandr and/or you are missing xwayland!!

Choose how you would like to manage your errors and begin the installation.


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

> [!WARNING]
> You should NEVER run the Nolvus Dashboard as root (or with sudo), nor should you run wine, winetricks, or protontricks this way either.

## Requirements

### Hardware Requirement

> [!WARNING]
> DON'T INSTALL THE MOD LIST ON A HDD!!!
> Installing on a HDD will cause you
> - Endless loading time
> - Textures not loading properly
> - Save Corruptions
> - Animation issues
> - Scripts not working as intended
>
> YOU ARE WARNED

<details>
<summary>Requirements for Nolvus Ascension (v5)</summary>
</details>

<details>
<summary>Requirements for Nolvus Awakening (v6)</summary>
</details>

> [!IMPORTANT]
> During the installation process, the installer will let you select the variants and installation options.

### Nexus

You will need a Nexus Mods account in order to download mods from Nexus using the installer.

Click [here](https://users.nexusmods.com/register) to create an account at nexusmods.com

You need to be a Nexus Premium user in order to have automatic downloads. The application will work without, but you will have to manually click for each mod you download and the total bandwidth will be limited to 3 MB/s.

If you subscribe to Nexus premium, you may have to wait a few minutes for the Nexus API to synchronize. You can check your premium status in the bottom right corner of the dashboard.

### Nolvus

You will also need to create an account on the Nolvus website. If you don't have your Nolvus account yet, click [here](https://www.nolvus.net/account/register) to create it.

### Software Requirements

Additionally you will need the following software installed through your package manager, or otherwise accessible in $PATH

- .NET Runtime 9
- ProtonPlus or ProtonUp-Qt
- glxinfo
- lspci
- xrandr
- xorg-xwayland
- winetricks
- protontricks

Example installation command for various distribution types:

```bash
# Arch, CachyOS, EndeavourOS, Manjaro
sudo pacman -S --needed dotnet-runtime-9.0 xorg-xrandr xorg-xwayland mesa-utils pciutils

# Fedora
sudo dnf install dotnet-runtime-9.0 xrandr xorg-x11-server-Xwayland glx-utils pciutils

# Ubuntu, Linux Mint, Pop!_OS
sudo apt install dotnet-runtime-9.0 x11-xserver-utils xwayland mesa-utils pciutils
```

> [!IMPORTANT]
> Bazzite and SteamOS are immutable and thus installing packages is vastly different than a traditional system. These distributions are not recommended and you will not receive support for them, though they may be capable of running Nolvus.

## Skyrim Setup

You will need a fresh and legal copy of Skyrim Anniversary Edition or Skyrim Special Edition with the Anniversary Upgrade from Steam.

> [!IMPORTANT]
> GOG or other versions are not supported.

Ensure you have the Anniversary content installed on Steam. Launch Vanilla Skyrim once to the main menu and when prompted click the Download button. Do not alt-tab off this screen and let it complete.


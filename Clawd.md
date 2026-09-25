![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/main/Nolvus.Dashboard/Assets/background-nolvus-banner.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Nolvus User Guide

This guide takes you from nothing to playing Nolvus on Linux, one step at a time. It assumes you
have never modded Skyrim on Linux before. If you already know your way around, the
[Quick checklist](#quick-checklist) at the end is all you need.

> [!IMPORTANT]
> Nolvus is **not officially supported on Linux**. Do not ask the Nolvus developers or the official
> Nolvus Discord for help with the Linux version. Use the
> [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) or
> [GitHub issues](https://github.com/sableeyed/NolvusDashboard/issues) instead.

> [!WARNING]
> **Never run the dashboard as root** or with `sudo`. The same goes for Fluorine, Wine and Proton.
> Running them as root creates files your normal user cannot change, and that breaks things in ways
> that are hard to undo.

## Contents

1. [How it all fits together](#how-it-all-fits-together)
2. [What you need](#what-you-need)
3. [Before you start](#before-you-start)
4. [Getting started](#getting-started)
5. [Installing Nolvus](#installing-nolvus)
6. [Playing for the first time](#playing-for-the-first-time)
7. [Everyday use](#everyday-use)
8. [When something goes wrong](#when-something-goes-wrong)
9. [Uninstalling](#uninstalling)
10. [Glossary](#glossary)
11. [Quick checklist](#quick-checklist)

---

## How it all fits together

There are three pieces, and it helps to know which does what:

| Piece | What it does |
| --- | --- |
| **Nolvus Dashboard** (this program) | Downloads and installs the Nolvus mod list, and lets you manage your installs afterwards. |
| **Fluorine Manager** | The mod manager you play through. It is a native Linux version of Mod Organizer 2. The dashboard installs it for you. |
| **Proton** | Lets Skyrim, a Windows game, run on Linux. Fluorine uses it to start the game. |

You install Nolvus **once** with the dashboard. After that you mostly press **Play**, which opens
Fluorine, and start the game from there.

---

## What you need

### Accounts

| Account | Needed? | Notes |
| --- | --- | --- |
| [Steam](https://store.steampowered.com/) with **Skyrim Special Edition** and the **Anniversary Edition** upgrade | Yes | Only the Steam version works. GOG and other versions are not supported. |
| [Nexus Mods](https://www.nexusmods.com/) | Yes | A **Premium** account is strongly recommended. Free accounts work, but you have to click a download button for every single mod and downloads are limited to 2 MB/s. |
| [Nolvus.net](https://www.nolvus.net/account/register) | Yes | This is a separate account from Nexus. |
| [Mega.nz](https://mega.nz/register) | Recommended | Some mods are hosted on Mega. Without an account, those downloads often fail. A free account is enough. |

### Software

Install these with your distribution's package manager (the program you normally use to install
software, such as `pacman`, `dnf` or `apt`):

| Software | Why |
| --- | --- |
| **.NET 9 Runtime** | The dashboard is built on it. Without it, the dashboard will not start at all. |
| **xrandr** | Detects your screen resolution for the installer. |
| **XWayland** | Only if your desktop uses Wayland. xrandr needs it to work there. Most desktops already have it. |
| **glxinfo** and **lspci** | Detect your graphics card for the installer's performance screen. |
| **ProtonPlus** or **ProtonUp-Qt** | Installs the Proton version Fluorine uses to run the game. These two are fine to install as Flatpaks. |

Example commands for common distributions:

```sh
# Arch, CachyOS, EndeavourOS, Manjaro
sudo pacman -S --needed dotnet-runtime-9.0 xorg-xrandr xorg-xwayland mesa-utils pciutils

# Fedora
sudo dnf install dotnet-runtime-9.0 xrandr xorg-x11-server-Xwayland glx-utils pciutils

# Ubuntu, Linux Mint, Pop!_OS
sudo apt install dotnet-runtime-9.0 x11-xserver-utils xwayland mesa-utils pciutils
```

If your distribution says it cannot find `dotnet-runtime-9.0`, follow Microsoft's
[.NET on Linux instructions](https://learn.microsoft.com/dotnet/core/install/linux) for your
distribution. To check it worked, run this in a terminal:

```sh
dotnet --list-runtimes
```

You should see a line starting with `Microsoft.NETCore.App 9.`.

> [!NOTE]
> You **do not** need winetricks or protontricks any more. Older guides listed them; Fluorine now
> sets up everything they used to do.

> [!NOTE]
> Immutable distributions such as **Bazzite** and **SteamOS** install software very differently.
> Nolvus may work on them, but they are not supported.

### Hardware and disk space

Nolvus is large and demanding. The installer's performance screen shows the requirements for the
options you pick, including how much disk space the install and its downloads need, and lets you
check whether your graphics card is supported. Make sure the drive you install to has that much free
space before you start.

---

## Before you start

### 1. Install Skyrim and let it download the Anniversary content

1. Install **Skyrim Special Edition** from Steam.
2. Start it once from Steam and wait at the **main menu**.
3. Skyrim now downloads the Anniversary Edition content (the Creation Club items). **Stay on the
   main menu and do not alt-tab away** until it has finished.
4. Quit the game.

Nolvus needs this content. The install fails without it.

### 2. Download the dashboard

1. Go to the [latest release](https://github.com/sableeyed/NolvusDashboard/releases/latest).
   Always use the latest version unless someone helping you says otherwise.
2. Download the file named `Binaries-<version>.tar.gz`.
3. Extract it. You can right-click it in your file manager and choose *Extract*, or run:

   ```sh
   tar xvzf Binaries-*.tar.gz
   ```

4. You now have a folder called `Nolvus`. Move it to where you want it to live, for example
   `~/Games/Nolvus`.

> [!TIP]
> Choose that location carefully:
> - By default, your Nolvus install goes **inside** this folder (in `Nolvus/Instances`), so put it
>   on a drive with plenty of free space. You can pick a different install location later.
> - Keep the path **short**. Skyrim's tools are Windows programs, and Windows has a limit on how long
>   a file path can be. A path like `~/Games/Nolvus` is good; something like
>   `/run/media/you/9c4e1f2a-6b3d-4a17-8e52-0d7fc3b91a84/Stuff/Modding/Nolvus` is asking for
>   trouble. See [Keeping paths short](https://github.com/sableeyed/NolvusDashboard/wiki/Migrating-to-Fluorine#keeping-paths-short)
>   if you cannot avoid a long one.
> - Do not put it inside your Steam library or your Skyrim folder.

---

## Getting started

Open the `Nolvus` folder and double-click **`NolvusDashboard`**. You can also start it from a
terminal:

```sh
cd ~/Games/Nolvus
./NolvusDashboard
```

**If nothing happens**, the .NET 9 Runtime is missing. Go back to [Software](#software). Starting
the dashboard from a terminal shows the error message, which helps if you need to ask for help.

The first time you open the dashboard, it walks you through three setup screens.

### Step 1: Select your Skyrim SE folder

<!-- Screenshot: "Select your Skyrim SE folder" screen -->

Click **Auto Detect**. The dashboard finds Skyrim in your Steam library, including Flatpak Steam.
If it cannot find it, click **Browse…** and select the folder that contains `SkyrimSE.exe`. For a
normal Steam install this is usually:

```
~/.local/share/Steam/steamapps/common/Skyrim Special Edition
```

If you have more than one Skyrim install, Auto Detect uses the first one it finds, so check the
path it fills in. When the path is right, click **Next**.

If you see *Skyrim Anniversary Edition not found*, Auto Detect could not find Skyrim. Check that it
is installed in Steam, then use **Browse…** to select its folder yourself.

### Step 2: Nexus authentication

<!-- Screenshot: "Nexus Authentication" screen -->

1. Click **Nexus SSO Authentication**. A browser window opens on the Nexus Mods website.
2. Log in to Nexus.
3. Click **Authorise** to let Nolvus use your account.
4. Back in the dashboard, a green message appears and the **Next** button becomes clickable. Click
   **Next**.

### Step 3: Nolvus credentials

Enter the username and password of your **Nolvus.net** account (not your Nexus account) and click
**Next**. If you do not have one yet, [register here](https://www.nolvus.net/account/register).

### Step 4: Mega account and other settings (recommended)

You are now at the main dashboard. Before installing, add your Mega account:

1. Click the **settings cog** next to your username at the top right.
2. Untick **Anonymous Connection**.
3. Enter the email address and password of your Mega account and click **Save**. The dashboard tells
   you whether it worked.
4. Click **Back**.

<!-- Screenshot: Global Settings screen -->

The same screen has two other settings you might want:

- **Number of simultaneous mods installation**: how many mods are installed at the same time.
  Lower it if your computer struggles during the install.
- **Auto Click Slow Download**: for **free** Nexus accounts. The dashboard clicks the
  *Slow download* button for you on each mod's download page, so you do not have to click it for
  every mod yourself.

---

## Installing Nolvus

The installer asks a series of questions, then downloads and installs everything. Use **Previous**
to go back and change an answer at any point before the install starts.

### 1. Choose your Nolvus version

<!-- Screenshot: instance selection screen -->

Pick the Nolvus version to install: **Awakening** (v6, the current version) or **Ascension** (v5).
Choose the **Language** to use. The language only affects the base game, not the mods, and it must
match the language Skyrim is set to in Steam. Click **Continue**.

### 2. Choose where to install

<!-- Screenshot: "Instance Paths" screen -->

- **Instance Directory** is where Nolvus is installed. By default it goes inside the dashboard
  folder, in `Instances`.
- **Archive Directory** is where the downloaded mod files are kept, so you can reinstall later
  without downloading everything again. Never put it inside the instance directory.
- **Enable Archiving** keeps those downloaded files. Turning it off saves disk space, but if you ever
  need to reinstall, everything has to be downloaded again.

If you already have a folder of Nolvus downloads from an earlier install, point **Archive
Directory** at it and the installer reuses those files. Click **Continue**.

### 3. Performance

<!-- Screenshot: performance screen -->

This screen decides how Nolvus looks and runs. The right-hand side shows the graphics card, CPU and
memory the dashboard detected, and the requirements for what you have picked.

- **Resolution**: normally your screen's resolution. If this list is empty or wrong, xrandr or
  XWayland is missing; see [Software](#software).
- **Variant**, **LODs**, **Anti Aliasing** and the other options trade looks for performance. If you
  are unsure, keep the defaults.
- **View supported GPUs** lists graphics cards and whether each one meets the requirements for your
  choices.

### 4. Options, difficulty and ENB

These screens set gameplay options (such as the user interface, combat and difficulty) and the
**ENB** preset, the lighting and colour style. They are the same choices as on Windows. If a choice
means nothing to you, the defaults are a good start. The
[Nolvus website](https://www.nolvus.net/) explains each option in detail.

### 5. Swap size

The dashboard reminds you to configure **swap** (Linux's equivalent of the Windows page file).
Nolvus uses a lot of memory, and too little swap can crash the game, especially with 16 GB of RAM.
The **here** link opens a guide to changing your swap size. You can do this after the install, but
do it before you play.

### 6. Download location (Nexus Premium only)

Premium users can pick the Nexus download server closest to them. This can make downloads faster.

### 7. Summary and start

<!-- Screenshot: "Installation Summary" screen -->

Check your choices. At the bottom, choose what should happen **when a mod fails to install**:

| Choice | What happens |
| --- | --- |
| Stop installation and display the error message | Stops at the first problem. |
| Stop the installation when 50 errors occurred | Keeps going through a few problems, but stops if there are many. |
| Don't stop installation and show all errors at end | Installs everything it can, then lists everything that failed. |

Click **Start**.

### 8. Let it run

The install takes a **long time**, often several hours, depending on your internet connection and
computer.

- **Free Nexus accounts:** a browser window opens for each mod. Click **Slow download** each time,
  or turn on **Auto Click Slow Download** (see [Step 4](#step-4-mega-account-and-other-settings-recommended)).
- **It is not frozen.** Some steps, especially the ones that build distant landscapes (LODGen and
  DynDOLOD), can show no progress for a long time. Let them finish.
- **Closed it by accident, or had to restart your computer?** Open the dashboard again. It offers to
  **Resume** the install from where it stopped.

If mods fail to install, the dashboard lists them with **Fix** (help for that problem) and
**Retry** buttons. Retry is often all it takes, especially for download problems.

When you see **Installation Completed**, click **Manage Instances**.

---

## Playing for the first time

These steps are only needed once.

### 1. Install a Proton version

Open **ProtonPlus** (or ProtonUp-Qt) and install one of these known-working Proton versions:

- GE-Proton 10.34
- GE-Proton 10.15
- GE-Proton 10.10
- proton-cachyos-10.0-20260102-slr-x86_64_v3
- proton-cachyos-11.0-20260602 (Steam Linux Runtime)

If you are unsure, pick **GE-Proton 10.34**.

### 2. Press Play

On the instance list, click **Play** on your Nolvus instance. Because Fluorine is not installed yet,
the dashboard offers to install it. Accept. It is about 200 MB and is installed once for all of your
instances.

> [!NOTE]
> Use **Play on the instance list** for this. The **Play** button inside an instance's details does
> not offer to install Fluorine.

### 3. Set up Fluorine's Wine prefix

Fluorine opens on your Nolvus instance. Before the game can start, Fluorine needs a **Wine prefix**:
a small Windows-like environment that Skyrim and the modding tools run in.

1. In Fluorine, open **Settings → Wine/Proton**.
2. Choose the Proton version you installed in step 1.
3. Click **Initialize Wine Prefix**.
4. Wait. The first run takes a few minutes.

You only do this once. Every Nolvus instance shares the same prefix.

### 4. Start the game

Start Nolvus from Fluorine. Skyrim opens with the whole mod list. The
[Nolvus Player Guide](https://www.nolvus.net/) covers what to do in the game itself.

For more detail on Fluorine (updates, running other Windows tools, repairing it), see
[Migrating to Fluorine](https://github.com/sableeyed/NolvusDashboard/wiki/Migrating-to-Fluorine).

---

## Everyday use

### Playing

Open the dashboard and click **Play**. Close Fluorine before pressing Play again. The dashboard
will not start a second copy.

To skip the dashboard, use **Manage → Add Desktop Shortcut** once. It puts a shortcut on your
desktop that opens Fluorine directly on that instance.

### The Manage menu

Each instance has a **Manage** button with these options:

| Option | What it does |
| --- | --- |
| **Instance** | Shows the instance's mod list, profile and load order. |
| **Add Desktop Shortcut** | Creates a desktop shortcut that opens Fluorine on this instance. |
| **Report to PDF** | Saves a report of your instance. Useful when asking for help. |
| **Keybinds** | Shows Nolvus's key bindings. |
| **User Manual** | Opens the Nolvus user manual. |
| **Enb Manager** | Changes your ENB preset without reinstalling. |
| **Delete Instance** | **Deletes the instance folder and everything in it**, and removes it from Fluorine. Your archive of downloaded files is kept. |
| **Remap Instance** | Use this after moving the instance to a different folder, to update the paths inside it. |

### Updating

- **The dashboard** checks for updates every time it starts. When there is a new version, it
  downloads it, restarts itself and carries on. You do not need to do anything.
- **Nolvus itself**: when a new version of the mod list is released, an **Update** button appears on
  your instance. Click it, read the change log, and follow the steps.
- **Fluorine** updates itself and tells you when an update is available.

### Installing another instance

Click **Add Instance** on the instance list and follow [Installing Nolvus](#installing-nolvus)
again.

---

## When something goes wrong

1. **Check the FAQ.** The [Frequently Asked Questions](https://github.com/sableeyed/NolvusDashboard/wiki/Frequently-Asked-Questions)
   cover the most common problems: Mega downloads failing, vanilla Skyrim starting instead of
   Nolvus, controller problems and more.
2. **Fluorine or game-launch problems:** see the troubleshooting section of
   [Migrating to Fluorine](https://github.com/sableeyed/NolvusDashboard/wiki/Migrating-to-Fluorine#troubleshooting).
3. **Everything else:** see the
   [Advanced Configuration and Troubleshooting guide](https://github.com/sableeyed/NolvusDashboard/wiki/Advanced-Configuration-and-Troubleshooting).

### Asking for help

Ask in the [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) or open a
[GitHub issue](https://github.com/sableeyed/NolvusDashboard/issues). To get a useful answer quickly,
include:

- Your **Linux distribution** and whether you use **Wayland or X11**.
- The **dashboard version**, which is part of the name of the file you downloaded.
- What you were doing and what happened, including the **exact error message** or a screenshot.
- The **dashboard log**. It is in the `Logs` folder inside the dashboard folder, named after the
  date, for example `Nolvus/Logs/2026-09-25.log`.
- For problems with an installed instance, a **Report to PDF** from the Manage menu.

Remember that Nolvus on Linux is maintained by one person in their spare time.

---

## Uninstalling

1. **Delete the instance** with **Manage → Delete Instance**. This deletes the instance folder and
   removes it from Fluorine's list. It keeps the archive of downloaded files, so delete the archive
   folder too if you no longer need it.
2. **Delete the `Nolvus` dashboard folder.** If your instance and archive are inside it (the
   default), this removes them too.
3. **Remove Fluorine** if you no longer need it:

   ```sh
   rm -rf ~/.local/share/fluorine
   ```

   This removes Fluorine and its Wine prefix. Fluorine's settings, including its list of instances,
   are in `~/.config/Mod Organizer Team/Mod Organizer.conf`, which you can delete as well.

Skyrim itself is untouched by all of this and stays installed in Steam.

---

## Glossary

| Term | Meaning |
| --- | --- |
| **Instance** | One installed copy of Nolvus, with its mods, settings and its own copy of the game. You can have more than one. |
| **Archive** | The downloaded mod files. Keeping them lets you reinstall without downloading everything again. |
| **STOCK GAME** | A clean copy of Skyrim inside your instance. Nolvus modifies this copy, never your Steam installation. |
| **Fluorine Manager** | The mod manager you play through; a native Linux version of Mod Organizer 2 (MO2). |
| **Proton** | Valve's compatibility layer that runs Windows games on Linux. GE-Proton is a community build of it. |
| **Wine prefix** | A folder containing a Windows-like environment for Windows programs to run in. Fluorine creates one for you. |
| **ENB** | A graphics add-on that changes Skyrim's lighting and colours. |
| **Swap** | Disk space Linux uses when memory runs out. The Linux version of the Windows page file. |
| **Nexus Premium** | A paid Nexus Mods membership. It makes downloads automatic and removes the speed limit. |

---

## Quick checklist

- [ ] .NET 9 Runtime, xrandr (plus XWayland on Wayland), glxinfo and lspci installed
- [ ] Skyrim SE from Steam, started once, with the Anniversary content downloaded
- [ ] Nexus, Nolvus.net and (recommended) Mega accounts
- [ ] Latest `Binaries-<version>.tar.gz` extracted somewhere with a short path and lots of free space
- [ ] Dashboard set up: Skyrim folder → Nexus login → Nolvus login → Mega in the settings
- [ ] Nolvus installed through the installer screens
- [ ] Swap size configured
- [ ] A Proton version installed with ProtonPlus or ProtonUp-Qt
- [ ] **Play** → install Fluorine → Settings → Wine/Proton → **Initialize Wine Prefix**
- [ ] Start the game from Fluorine

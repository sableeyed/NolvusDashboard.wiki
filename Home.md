![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/main/Nolvus.Dashboard/Assets/background-nolvus-banner.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard)

</div>

---
# WIKI PENDING A FULL REWRITE
---


# Frequently Asked Questions

Below you will find some issues that frequently arose during testing/installation.

## Why is vanilla Skyrim launching?

The most likely cause is that `gamePath` in ModOrganizer.ini is pointing to the Steam version of Skyrim and NOT the `STOCK GAME` folder.

To fix it, ensure that your `[General]` section in ModOrganizer.ini looks something like this:

```
[General]
gameName=Skyrim Special Edition
selected_profile=@ByteArray(Nolvus Awakening)
gamePath=@ByteArray(X:\\Instances\\Nolvus Awakening\\STOCK GAME)
version=2.4.4
first_start=false
```

## Why is the mod 'ENB Binaries' hanging/unable to install?

This is a long-standing and not easily reproducible bug. Simply close the Dashboard and reopen it. Your installation will pick up where it left off.

## KiLoader detected an unexpected unrecoverable exception from a plugin

Try deleting your prefix and initializing it with different versions of proton and reinstall the dependencies. proton-cachyos-slr seems to work well if that is available to you. If that/other various versions to do not work, try updating KiLoader and ENB Satellite to the latest version, which should fix the problem.

## What Proton version should I use?

GE-Proton 10.10 is generally the most stable, though Custom Skills is broken on it UNLESS you fully wait for the menu to load (without alt tabbing before the entire menu is loaded, aka you can click Continue/New/Load game etc).  GE-Proton 10.11 seems to work OK as well. If you need to interact with Nemesis Unlimited Behavior Engine, you will need to use Proton 8. If you are having issues with BodySlide try Proton 9.  **NOTE: Proton 8 and 9 for Nemesis and Bodyslide respectively will only work for the executable itself, in game menus will not work for them (e.g. the CBBE option in character creation will not work no matter what you do)!**

## What about Gentoo?
- Compile xdelta3 with the LZMA flag
- make sure all required libraries are in PATH

## What about Bazzite?

Check the Bazzite Instructions part of the Wiki.

## Unable to download Mega Files?

Make sure your account is not locked, or try VPN, or try Anonymous Mode.

## Unable to download High Poly Head?

Same issue as on Windows. Download it manually and place it in `Cache/Downloads` and try again.  Download from [here](https://drive.proton.me/urls/DFR468E018#R2sP405xQ4mz).

## rundll32.exe could not be started

Ignore it and press "no".

## I have issues compiling ReShade/ENB Shaders

install `d3dcompiler_47` to your prefix. Place a copy in the STOCK GAME folder if the issue persists.

## MO2 is not launching at all

Follow the [manual steps](https://github.com/sableeyed/NolvusDashboard/wiki/Post-Installation#nolvus-launcher) for the redirector

## MO2 Failed to set up data paths / Your user probably lacks permission

Check your ModOrganizer.ini and check your wine drive settings

`z:` must map to `/`

`x:` must map to `/path/to/Nolvus` where `Nolvus` is the folder that contains `Instances`

Make sure vcrun2022/dotnet48 are installed on the proton prefix

Compare your ModOrganizer.ini to this one

```
[General]
gameName=Skyrim Special Edition
selected_profile=@ByteArray(Nolvus Awakening)
gamePath=@ByteArray(X:\\Instances\\Nolvus Awakening\\STOCK GAME)
version=2.4.4
first_start=false

[PluginPersistance]
Python%20Proxy\tryInit=false

[recentDirectories]
size=0

[Widgets]
SettingsDialog_tabWidget_index=0
MainWindow_executablesListBox_index=1
MainWindow_tabWidget_index=0
MainWindow_dataTabShowOnlyConflicts_checked=false
MainWindow_dataTabShowFromArchives_checked=false
MainWindow_groupCombo_index=0
MainWindow_modList_index=DLC: HearthFires, DLC: Dragonborn, DLC: Dawnguard, Overwrite
MainWindow_filters_index=0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
MainWindow_filtersAnd_checked=true
MainWindow_filtersOr_checked=false
MainWindow_filtersSeparators_index=0

[Geometry]
ProfilesDialog_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\0\0\x2\xce\0\0\x1N\0\0\x4\xb1\0\0\x2\xb9\0\0\x2\xcf\0\0\x1m\0\0\x4\xb0\0\0\x2\xb8\0\0\0\0\0\0\0\0\a\x80\0\0\x2\xcf\0\0\x1m\0\0\x4\xb0\0\0\x2\xb8)
MainWindow_state=@ByteArray(\0\0\0\xff\0\0\0\0\xfd\0\0\0\x1\0\0\0\x3\0\0\a\x80\0\0\0\x30\xfc\x1\0\0\0\x1\xfb\0\0\0\xe\0l\0o\0g\0\x44\0o\0\x63\0k\x1\0\0\0\0\0\0\a\x80\0\0\0^\0\xff\xff\xff\0\0\a\x80\0\0\x3\x8f\0\0\0\x4\0\0\0\x4\0\0\0\b\0\0\0\b\xfc\0\0\0\x1\0\0\0\x2\0\0\0\x1\0\0\0\xe\0t\0o\0o\0l\0\x42\0\x61\0r\x1\0\0\0\0\xff\xff\xff\xff\0\0\0\0\0\0\0\0)
MainWindow_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\0\0\0\x2\0\0\0\x5\0\0\a}\0\0\x4\x35\0\0\0\0\0\0\0\xf7\0\0\x5\x13\0\0\x4\x16\0\0\0\0\x2\0\0\0\a\x80\0\0\0\0\0\0\0\x1b\0\0\a\x7f\0\0\x4\x37)
MainWindow_docks_logDock_size=48
MainWindow_menuBar_visibility=true
MainWindow_statusBar_visibility=true
MainWindow_toolBar_visibility=true
toolbar_size=@Size(42 36)
toolbar_button_style=0
MainWindow_splitter_state=@ByteArray(\0\0\0\xff\0\0\0\x1\0\0\0\x2\0\0\x3\xf3\0\0\x2\xb0\x1\xff\xff\xff\xff\x1\0\0\0\x1\0)
MainWindow_categoriesSplitter_state=@ByteArray(\0\0\0\xff\0\0\0\x1\0\0\0\x2\0\0\x1\b\0\0\x2\xe2\0\xff\xff\xff\xff\x1\0\0\0\x1\0)
MainWindow_monitor=0
MainWindow_categoriesGroup_visibility=false
MainWindow_espList_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\x2\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x2\xd5\0\0\0\x4\x1\x1\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x4\0\0\x1M\0\0\0\x1\0\0\0\0\0\0\0'\0\0\0\x1\0\0\0\0\0\0\0\x31\0\0\0\x1\0\0\0\0\0\0\x1\x30\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x44)
MainWindow_downloadView_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\x1\x1\0\0\0\0\0\0\0\0\0\0\0\b\xf0\0\0\0\x4\0\0\0\x4\0\0\0\x64\0\0\0\x5\0\0\0\x64\0\0\0\x6\0\0\0\x64\0\0\0\a\0\0\0\x64\0\0\x2l\0\0\0\b\x1\x1\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\b\0\0\x1U\0\0\0\x1\0\0\0\0\0\0\0O\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\x3\xe8\x1\0\0\0\0)
MainWindow_savegameList_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x2l\0\0\0\x2\x1\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x2\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x2\b\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
MainWindow_dataTree_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x2X\0\0\0\x5\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x5\0\0\0\xc8\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
MainWindow_modList_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\t\x1\0\0\0\0\0\0\0\0\0\0\0\vh\x5\0\0\0\x5\0\0\0\x3\0\0\0'\0\0\0\x5\0\0\0'\0\0\0\x6\0\0\0'\0\0\0\b\0\0\0'\0\0\0\n\0\0\0'\0\0\x4P\0\0\0\v\x1\x1\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0#\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\v\0\0\x1\xf8\0\0\0\x1\0\0\0\0\0\0\0\x38\0\0\0\x1\0\0\0\0\0\0\0(\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0:\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\x31\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\x1\x8d\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\x3\xe8\x1\0\0\0\x31)

[Settings]
log_level=3
language=en
compact_downloads=false
meta_downloads=false
autohide_downloads=false
check_for_updates=true
use_prereleases=false
center_dialogs=false
show_change_game_confirmation=true
double_click_previews=true
overwrittenLooseFilesColor=@Variant(\0\0\0\x43\x1@@\0\0\xff\xff\0\0\0\0)
overwritingLooseFilesColor=@Variant(\0\0\0\x43\x1@@\xff\xff\0\0\0\0\0\0)
overwrittenArchiveFilesColor=@Variant(\0\0\0\x43\x1@@\0\0\xff\xff\xff\xff\0\0)
overwritingArchiveFilesColor=@Variant(\0\0\0\x43\x1@@\xff\xff\0\0\xff\xff\0\0)
containsPluginColor=@Variant(\0\0\0\x43\x1@@\0\0\0\0\xff\xff\0\0)
containedColor=@Variant(\0\0\0\x43\x1@@\0\0\0\0\xff\xff\0\0)
colorSeparatorScrollbars=true
display_foreign=true
collapsible_separators_asc=true
collapsible_separators_dsc=true
collapsible_separators_conflicts_from=true
collapsible_separators_conflicts_to=true
collapsible_separators_per_profile=false
save_filters=false
auto_collapse_on_hover=false
autocheck_update_install=true
collapsible_separators_icons_1=true
collapsible_separators_icons_2=true
collapsible_separators_icons_3=true
collapsible_separators_icons_7=true
base_directory=X:\\Instances\\Nolvus Awakening\\MODS
crash_dumps_type=1
crash_dumps_max=5
loot_log_level=2
endorsement_integration=true
tracked_integration=true
hide_api_counter=false
force_enable_core_files=true
lock_gui=true
archive_parsing_experimental=false
offline_mode=false
use_proxy=false
use_custom_browser=false
custom_browser=
executable_blacklist="Chrome.exe;Firefox.exe;TSVNCache.exe;TGitCache.exe;Steam.exe;GameOverlayUI.exe;Discord.exe;GalaxyClient.exe;Spotify.exe"
filter_regex=false
regex_case_sensitive=false
regex_extended=false
filter_scroll_to_selection=false
style=vs15 Dark-Orange.qss

[Servers]
size=0

[Plugins]
BAIN%20Wizard%20Installer\prefer_fomod=true
BAIN%20Wizard%20Installer\prefer_omod=false
BAIN%20Wizard%20Installer\priority=120
BSA%20Extractor\only_alternate_source=true
BSA%20Packer\blacklisted_files=".txt;.hkx;.xml;.ini"
BSA%20Packer\create_plugins=false
BSA%20Packer\hide_loose_assets=false
Basic%20diagnosis%20plugin\check_alternategames=false
Basic%20diagnosis%20plugin\check_conflict=true
Basic%20diagnosis%20plugin\check_errorlog=true
Basic%20diagnosis%20plugin\check_fileattributes=false
Basic%20diagnosis%20plugin\check_font=true
Basic%20diagnosis%20plugin\check_missingmasters=true
Basic%20diagnosis%20plugin\check_overwrite=true
Basic%20diagnosis%20plugin\ow_ignore_empty=false
Basic%20diagnosis%20plugin\ow_ignore_log=false
Bundle%20Installer\auto_reinstall=true
DDS%20Preview%20Plugin\background%20a=0
DDS%20Preview%20Plugin\background%20b=0
DDS%20Preview%20Plugin\background%20g=0
DDS%20Preview%20Plugin\background%20r=0
DDS%20Preview%20Plugin\log%20gl%20errors=false
Enderal%20Support%20Plugin\sse_downloads=false
FNIS%20Checker\sensitive=false
FNIS%20Integration%20Tool\fnis-path=
FNIS%20Integration%20Tool\initialised=false
FNIS%20Integration%20Tool\output-logs-path=
FNIS%20Integration%20Tool\output-logs-to-mod=true
FNIS%20Integration%20Tool\output-path=
FNIS%20Integration%20Tool\output-to-mod=true
Fomod%20Installer\prefer=true
Fomod%20Installer\see_disabled_mods=false
Fomod%20Installer\use_any_file=false
Fomod%20Installer%20C%23\prefer=true
INI%20Editor\associated=true
INI%20Editor\external=false
Preview%20Base\blacklisted_extensions=
Python%20Proxy\python_dir=
Simple%20Installer\silent=false
Skyrim%20Special%20Edition%20Support%20Plugin\enderal_downloads=false
Skyrim%20Support%20Plugin\sse_downloads=false

[pluginBlacklist]
size=0

[customExecutables]
size=8
1\arguments=
1\binary=X:/Instances/Nolvus Awakening/STOCK GAME/skse64_loader.exe
1\hide=false
1\ownicon=true
1\steamAppID=
1\title=SKSE
1\toolbar=true
1\workingDirectory=X:\\Instances\\Nolvus Awakening\\STOCK GAME
2\arguments=
2\binary=X:/Instances/Nolvus Awakening/STOCK GAME/SkyrimSE.exe
2\hide=true
2\ownicon=true
2\steamAppID=
2\title=Skyrim Special Edition
2\toolbar=false
2\workingDirectory=X:\\Instances\\Nolvus Awakening\\STOCK GAME
3\arguments=
3\binary=X:/Instances/Nolvus Awakening/STOCK GAME/SkyrimSELauncher.exe
3\hide=true
3\ownicon=true
3\steamAppID=
3\title=Skyrim Special Edition Launcher
3\toolbar=false
3\workingDirectory=X:\\Instances\\Nolvus Awakening\\STOCK GAME
4\arguments=
4\binary=X:/Instances/Nolvus Awakening/MO2/explorer++/Explorer++.exe
4\hide=true
4\ownicon=true
4\steamAppID=
4\title=Explore Virtual Folder
4\toolbar=false
4\workingDirectory=X:\\Instances\\Nolvus Awakening\\MO2\\explorer++
5\arguments=
5\binary=X:/Instances/Nolvus Awakening/MODS/mods/Nemesis Unlimited Behavior Engine/Nemesis_Engine/Nemesis Unlimited Behavior Engine.exe
5\hide=false
5\ownicon=true
5\steamAppID=
5\title=Nemesis Unlimited Behavior Engine
5\toolbar=true
5\workingDirectory=X:\\Instances\\Nolvus Awakening\\MODS\\mods\\Nemesis Unlimited Behavior Engine\\Nemesis_Engine
6\arguments=-D:"X:\Instances\Nolvus Awakening\STOCK GAME\Data" -I:"X:\Instances\Nolvus Awakening\MODS\profiles\Nolvus Awakening\Skyrim.ini" -P:"X:\Instances\Nolvus Awakening\MODS\profiles\Nolvus Awakening\plugins.txt"
6\binary=X:/Instances/Nolvus Awakening/TOOLS/SSE Edit/SSEEdit.exe
6\hide=false
6\ownicon=true
6\steamAppID=
6\title=xEdit
6\toolbar=true
6\workingDirectory=X:\\Instances\\Nolvus Awakening\\TOOLS\\SSE Edit
7\arguments=
7\binary=X:/Instances/Nolvus Awakening/TOOLS/SSE Edit/SSEEditQuickAutoClean.exe
7\hide=false
7\ownicon=true
7\steamAppID=
7\title=xEdit Cleaning
7\toolbar=false
7\workingDirectory=X:\\Instances\\Nolvus Awakening\\TOOLS\\SSE Edit
8\arguments=
8\binary=X:/Instances/Nolvus Awakening/MODS/mods/BodySlide and Outfit Studio/CalienteTools/BodySlide/BodySlide x64.exe
8\hide=false
8\ownicon=true
8\steamAppID=
8\title=Body Slide
8\toolbar=true
8\workingDirectory=X:\\Instances\\Nolvus Awakening\\MODS\\mods\\BodySlide and Outfit Studio\\CalienteTools\\BodySlide
```



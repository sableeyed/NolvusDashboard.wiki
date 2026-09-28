![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/dev/Nolvus.Dashboard/Assets/background-nolvus-banner-orange.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Frequently Asked Questions

Below you will find common issues that may arise during/after installation and how to resolve them. The answers to these questions assume that you have followed the user guide steps, for example if you used the Dashboard to perform Post Installation tasks, your Nolvus install will be on the `X:\` drive. Think of this like `C:\` or `D:\` on Windows.

## Q: Why is Vanilla Skyrim launching?

The most likely issue is that the `gamePath` variable in ModOrganizer.ini is pointing to the Steam installation of Skyrim and not the Nolvus `STOCK GAME` folder.

To fix this, open ModOrganizer.ini in a text editor and ensure the `[General]` section and `[Settings]` section looks like this:

```
[General]
gameName=Skyrim Special Edition
selected_profile=@ByteArray(Nolvus Awakening)
gamePath=@ByteArray(X:\\Instances\\Nolvus Awakening\\STOCK GAME)
version=2.4.4
first_start=false
...
[Settings]
base_directory=X:\\Instances\\Nolvus Awakening\\MODS
```

Save the file and try to launch it again.

## Q: Why is my Dashboard hanging/making no progress during Mod list installation

This is a bug with the built in web browser and it usually only happens after 'ENB Binaries' have been downloaded. All you need to do is restart the dashboard, and it will resume where it left off. If you see the mods "LodGen" or "DyndoLOD" appear as though they are stuck on "extracting", do NOT close the dashboard. These are huge files and just take a long time to process.

## Q: KiLoader detected an unexpected unrecoverable exception from a plugin

Try to install the latest version of [KiLoader ENB Satellite](https://www.nexusmods.com/skyrimspecialedition/mods/99404?tab=files)

If this does not fix the issue, you may need to delete your Skyrim Proton Prefix and create it with a different Proton version

## Q: What Proton version should I use?

GE-Proton 10.10 is generally the most stable. Advanced users may try Proton-CachyOS but it may require custom launch options in Steam.

## Q: I am unable to download files hosted on Mega

Make sure your Mega account is not locked, or try a VPN, or try Anonymous Mode.

## Q: I am unable to download High Poly Head

This file is hosted on Google Drive and is usually Rate Limited. Download it manually and place the mod in `Cache/Downloads` folder in the Nolvus dashboard folder.

## Q: I am unable to download Olivier Magic Casting

This file is hosted on Google Drive and is usually Rate Limited. Download it manually and place the mod in `Cache/Downloads` folder in the Nolvus dashboard folder.

## Q: rundll32.exe could not be started

This is safe to ignore, just press "no"

## Q: I have issues compiling ReShade/ENB Shaders

This should not be an issue if you performed the automated Post Install tasks successfully, otherwise find a copy of `d3dcompiler_47.dll` and place it in the `STOCK GAME` folder of your Nolvus install.

## Q: MO2 is not launching

You will need to install the Steam Redirector as shown in the user guide. If that did not work, please install it [manually](https://github.com/sableeyed/NolvusDashboard/wiki/Post-Installation#nolvus-launcher).

## Q: My controller is not working

Open your steam launch options for Skyrim and set (or add) the following `PROTON_DISABLE_HIDRAW=1 %command%` parameters. If you already have something with `%command%`, just add `PROTON_DISABLE_HIDRAW=1` somewhere before it.

## Q: MO2 failed to set up data paths / Your user probably lacks permission

### Check your ModOrganizer.ini and wine drive settings
- `Z:` must map to `/` (this is the default for every wine prefix)
- `X:` must map to `/path/to/Nolvus` where `Nolvus` is the folder that contains the `Instances` folder (e.g., `/home/maddie/Library/Nolvus`)
  * My full path to Nolvus Awakening looks like this `/home/maddie/Library/Nolvus/Instances/Nolvus Awakening`, you MUST have `X:` pointing to the `Nolvus` folder that contains the `Instances` folder, unless you know what you are doing and can resolve errors manually!
- Make sure you have ran `protontricks 489830 vcrun2022 dotnet48 d3dcompiler_47 dxvk`
- Compare your ModOrganizer.ini to the one listed below (If you followed the above instructions you can use this ModOrganizer.ini, just replace "Nolvus Awakening" with your instance name if applicable - like "Nolvus Ascension" or "Graphics Only", etc.)

```
[General]
gameName=Skyrim Special Edition
selected_profile=@ByteArray(Nolvus Awakening)
gamePath=@ByteArray(X:\\Instances\\Nolvus Awakening\\STOCK GAME)
version=2.4.4
first_start=false
backup_install=false

[PluginPersistance]
Python%20Proxy\tryInit=false

[Widgets]
SettingsDialog_tabWidget_index=3
MainWindow_executablesListBox_index=1
MainWindow_tabWidget_index=0
MainWindow_dataTabShowOnlyConflicts_checked=false
MainWindow_dataTabShowFromArchives_checked=false
MainWindow_groupCombo_index=0
MainWindow_modList_index=@Invalid()
MainWindow_filters_index=0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
MainWindow_filtersAnd_checked=true
MainWindow_filtersOr_checked=false
MainWindow_filtersSeparators_index=0
ModInfoTabOrder=tabText tabIni tabImages tabESPs tabConflicts tabCategories tabNexus tabNotes tabFiles
ModInfoDialog_tabWidget_index=0
ModInfoDialog_imagesShowDDS_checked=false
ModInfoDialog_tabConflictsTabs_index=0
ModInfoDialog_conflictsAdvancedShowNoConflict_checked=true
ModInfoDialog_conflictsAdvancedShowAll_checked=true
ModInfoDialog_conflictsAdvancedShowNearest_checked=false

[Geometry]
ProfilesDialog_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\0\0\x2\xce\0\0\x1N\0\0\x4\xb1\0\0\x2\xb9\0\0\x2\xcf\0\0\x1m\0\0\x4\xb0\0\0\x2\xb8\0\0\0\0\0\0\0\0\a\x80\0\0\x2\xcf\0\0\x1m\0\0\x4\xb0\0\0\x2\xb8)
MainWindow_state=@ByteArray(\0\0\0\xff\0\0\0\0\xfd\0\0\0\x1\0\0\0\x3\0\0\x3\xbb\0\0\0\x30\xfc\x1\0\0\0\x1\xfb\0\0\0\xe\0l\0o\0g\0\x44\0o\0\x63\0k\x1\0\0\0\0\0\0\x3\xbb\0\0\0^\0\xff\xff\xff\0\0\x3\xbb\0\0\x1\x61\0\0\0\x4\0\0\0\x4\0\0\0\b\0\0\0\b\xfc\0\0\0\x1\0\0\0\x2\0\0\0\x1\0\0\0\xe\0t\0o\0o\0l\0\x42\0\x61\0r\x1\0\0\0\0\xff\xff\xff\xff\0\0\0\0\0\0\0\0)
MainWindow_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\0\0\0\x2\xff\xff\xff\xfe\0\0\x3\xb8\0\0\x1\xff\0\0\0\0\0\0\0\x14\0\0\x3\xba\0\0\x2~\0\0\0\0\x2\0\0\0\a\x80\0\0\0\0\0\0\0\x14\0\0\x3\xba\0\0\x2\x1)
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
MainWindow_espList_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\x2\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x1\xe9\0\0\0\x4\x1\x1\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x4\0\0\x1M\0\0\0\x1\0\0\0\0\0\0\0'\0\0\0\x1\0\0\0\0\0\0\0\x31\0\0\0\x1\0\0\0\0\0\0\0\x44\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x44)
MainWindow_downloadView_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\x1\x1\0\0\0\0\0\0\0\0\0\0\0\b\xf0\0\0\0\x4\0\0\0\x6\0\0\0\x64\0\0\0\a\0\0\0\x64\0\0\0\x4\0\0\0\x64\0\0\0\x5\0\0\0\x64\0\0\x2l\0\0\0\b\x1\x1\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\b\0\0\x1U\0\0\0\x1\0\0\0\0\0\0\0O\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\x3\xe8\x1\0\0\0\0)
MainWindow_savegameList_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x2l\0\0\0\x2\x1\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x2\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x2\b\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
MainWindow_dataTree_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x2l\0\0\0\x5\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x5\0\0\0\xc8\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0x\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
MainWindow_modList_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\t\x1\0\0\0\0\0\0\0\0\0\0\0\vh\x5\0\0\0\x5\0\0\0\n\0\0\0'\0\0\0\b\0\0\0'\0\0\0\x3\0\0\0'\0\0\0\x6\0\0\0'\0\0\0\x5\0\0\0'\0\0\x4P\0\0\0\v\x1\x1\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0#\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\v\0\0\x1\xf8\0\0\0\x1\0\0\0\0\0\0\0\x38\0\0\0\x1\0\0\0\0\0\0\0(\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0:\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\x31\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\x1\x8d\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\x3\xe8\x1\0\0\0\x31)
InstanceManagerDialog_geometry="@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\xff\xff\xf5\xcc\0\0\x2y\xff\xff\xf9;\0\0\x4\xa7\xff\xff\xf5\xca\0\0\x2\x8f\xff\xff\xf9=\0\0\x4\xa9\0\0\0\x1\0\0\0\0\x5\xa0\xff\xff\xf5\xca\0\0\x2\x8f\xff\xff\xf9=\0\0\x4\xa9)"
ProblemsDialog_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\xff\xff\xf6g\0\0\x2\xca\xff\xff\xf8\xa0\0\0\x4U\xff\xff\xf6\x65\0\0\x2\xe0\xff\xff\xf8\xa2\0\0\x4W\0\0\0\x1\0\0\0\0\x5\xa0\xff\xff\xf6\x65\0\0\x2\xe0\xff\xff\xf8\xa2\0\0\x4W)
EditExecutablesDialog_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\0\0\0\xb3\0\0\x1\x64\0\0\x4\x9d\0\0\x3w\0\0\0\xb1\0\0\x1z\0\0\x4\x9f\0\0\x3y\0\0\0\0\0\0\0\0\a\x80\0\0\0\xb1\0\0\x1z\0\0\x4\x9f\0\0\x3y)
ModInfoDialog_tabTextSplitter_state=@ByteArray(\0\0\0\xff\0\0\0\x1\0\0\0\x2\0\0\0\xc8\0\0\0\xc4\0\xff\xff\xff\xff\x1\0\0\0\x1\0)
ModInfoDialog_tabIniSplitter_state=@ByteArray(\0\0\0\xff\0\0\0\x1\0\0\0\x2\0\0\0\xc8\0\0\0\xc4\x1\xff\xff\xff\xff\x1\0\0\0\x1\0)
ModInfoDialog_tabImagesSplitter_state=@ByteArray(\0\0\0\xff\0\0\0\x1\0\0\0\x2\0\0\0\x80\0\0\0\x66\0\xff\xff\xff\xff\x1\0\0\0\x1\0)
ModInfoDialog_ESPsSplitter_state=@ByteArray(\0\0\0\xff\0\0\0\x1\0\0\0\x2\0\0\0^\0\0\0\x87\x1\xff\xff\xff\xff\x1\0\0\0\x1\0)
ModInfoDialog_overwriteExpander_state=@ByteArray(\x1)
ModInfoDialog_overwrittenExpander_state=@ByteArray(\x1)
ModInfoDialog_noConflictExpander_state=@ByteArray(\0)
ModInfoDialog_overwriteTree_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\xc8\0\0\0\x2\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x2\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
ModInfoDialog_noConflictTree_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x64\0\0\0\x1\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x1\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
ModInfoDialog_overwrittenTree_state=@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\xc8\0\0\0\x2\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x2\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)
ModInfoDialog_conflictsAdvancedList_state="@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\x1\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x1,\0\0\0\x3\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x3\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)"
ModInfoDialog_filetree_state="@ByteArray(\0\0\0\xff\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\x2l\0\0\0\x4\x1\x1\0\x1\0\0\0\0\0\0\0\0\0\0\0\0\x64\xff\xff\xff\xff\0\0\0\x81\0\0\0\0\0\0\0\x4\0\0\x1,\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0\x64\0\0\0\x1\0\0\0\0\0\0\0x\0\0\0\x1\0\0\0\0\0\0\x3\xe8\0\0\0\0\x64)"
ModInfoDialog_geometry="@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\xff\xff\xf5\xdd\0\0\x2{\xff\xff\xf9*\0\0\x4\xa4\xff\xff\xf5\xdb\0\0\x2\x91\xff\xff\xf9,\0\0\x4\xa6\0\0\0\x1\0\0\0\0\x5\xa0\xff\xff\xf5\xdb\0\0\x2\x91\xff\xff\xf9,\0\0\x4\xa6)"
SettingsDialog_geometry=@ByteArray(\x1\xd9\xd0\xcb\0\x3\0\0\0\0\x2\x1c\0\0\0\xd9\0\0\x5K\0\0\x3<\0\0\x2\x1a\0\0\0\xef\0\0\x5M\0\0\x3>\0\0\0\0\0\0\0\0\a\x80\0\0\x2\x1a\0\0\0\xef\0\0\x5M\0\0\x3>)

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
6\arguments=-D:\"X:\\Instances\\Nolvus Awakening\\STOCK GAME\\Data\" -I:\"X:\\Instances\\Nolvus Awakening\\MODS\\profiles\\Nolvus Awakening\\Skyrim.ini\" -P:\"X:\\Instances\\Nolvus Awakening\\MODS\\profiles\\Nolvus Awakening\\plugins.txt\"
6\binary=X:/Instances/Nolvus Awakening/TOOLS/SSE Edit/SSEEdit.exe
6\hide=false
6\ownicon=true
6\steamAppID=
6\title=xEdit
6\toolbar=true
6\workingDirectory=X:/Instances/Nolvus Awakening/TOOLS/SSE Edit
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

[DialogChoices]
steamQuery\BodySlide%20x64.exe=65536
steamQuery\Nemesis%20Unlimited%20Behavior%20Engine.exe=65536
steamQuery\SSEEdit.exe=65536

```



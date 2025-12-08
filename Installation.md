# Getting Started
In order to run this program you will need the following libraries:
- .NET Runtime 9.0
- KDE Ark
- xdelta3
- wine
- winetricks
- protontricks

Most of these are expected to be reachable through `/usr/bin/`

KDE Ark is needed because `unar`, `bsdtar`, and `7z` have failed to extract certain CP1252 encoded files resulting in corrupt symbols in the file name. This prevents installation from succeeding.

xdelta3 is needed for binary diffing of files (i.e. to downgrade Skyrim).

wine is needed for BSArch.

Installing through this app should be a near identical process to installing on Windows.

# Post Installation

Check out the [Proton Configuration](https://github.com/sableeyed/NolvusDashboard/wiki/Proton-Configuration) page for information on how to get started with launching MO2/Nolvus.
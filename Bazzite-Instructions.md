# The content on this page is stale and should no longer be used!
---
# Introduction

Bazzite is an immutable distribution so it works vastly different than a traditional Linux system.

# Software Requirements

First you should make sure you have unzip installed. This needs to be accessible at `/usr/bin/unzip`.

Next you need to install `xdelta3` and `.NET 9.0`. You must install the system packages and you can do so with the follow command: 
`sudo rpm-ostree install xdelta dotnet-runtime-9.0`

You will need to restart for your changes to take effect.

# Wine

First off, if you have issues with Bottles, read their docs. This one in particular may be helpful https://docs.usebottles.com/flatpak/expose-directories

Bazzite does not ship with wine and you cannot install wine through ostree, so we will need a frontend to manage it, install Bottles from Bazaar if you do not have it already.

Once you have bottles installed run the following command in terminal: `mkdir -p ~/.local/share/NolvusDashboard`

Next, open Bottles and "Create New Bottle":

- Enter the name of `prefix` (lowercase)
- Select "Custom"
- Select your preferred Runner (use wine and not proton)
- For bottle directory type: `file:///var/home/{username}/.local/share/NolvusDashboard/` and then press "Select"

The default location for Bottles (soda, based on Wine 9.0) runner is `file:///var/home/{username}/.var/app/com.usebottles.bottles/runners/soda-9.0-1/bin/wine` or if you know what you are doing you can pick a different one. Hidden files are not displayed in Dolphin so it may be difficult to find in the File Picker. 

If you did everything correctly, you should see something like this:

<img width="495" height="494" alt="image" src="https://github.com/user-attachments/assets/5494c54e-2877-4ad0-abef-1ff99ac4888e" />


When you are satisfied, you can click "Create"

# Dependencies

After your bottle is created, click on it and find "Dependencies". In the list, look for vcredist2022 and install it.

You should now be able to run through the Nolvus installation.


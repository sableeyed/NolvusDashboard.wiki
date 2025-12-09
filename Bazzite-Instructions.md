# Introduction

Bazzite is an immutable distribution so it works vastly different than a traditional Linux system.

# Software Requirements

First you should make sure you have KDE Ark installed. This needs to be accessible at `/usr/bin/ark`.

Next you need to install `xdelta3` and `.NET 9.0`. You must install the system packages and you can do so with the follow command: 
`sudo rpm-ostree install xdelta dotnet-runtime-9.0`

You will need to restart for your changes to take effect.

# Wine

Bazzite does not ship with wine and you cannot install wine through ostree, so we will need a frontend to manage it, install Bottles from Bazaar if you do not have it already.

Once you have bottles installed run the following command in terminal: `mkdir -p ~/.local/share/NolvusDashboard`

Next, open Bottles and "Create New Bottle":

- Enter the name of `prefix` (lowercase)
- Select "Application"
- Select your preferred Runner (use wine and not proton)
- For bottle directory type: `file:///var/home/{username}/.local/share/NolvusDashboard/` and then press "Select"

The default location for Bottles (soda, based on Wine 9.0) runner is `file:///var/home/{username}/.var/app/com.usebottles.bottles/runners/soda-9.0-1/bin/wine` or if you know what you are doing you can pick a different one. Hidden files are not displayed in Dolphin so it may be difficult to find in the File Picker. 

If you did everything correctly, you should see something like this:

<img width="501" height="499" alt="image" src="https://github.com/user-attachments/assets/157f3098-83d4-4608-aff6-7c7e981e95ee" />


When you are satisfied, you can click "Create"


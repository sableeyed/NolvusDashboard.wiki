# Introduction

Bazzite is an immutable distribution so it works vastly different than a traditional Linux system.

# Software Requirements

First you should make sure you have KDE Ark installed. This needs to be accessible at `/usr/bin/ark`.

Next you need to install `xdelta3` and `.NET 9.0`. You must install the system packages and you can do so with the follow command: 
`sudo rpm-ostree install xdelta dotnet-runtime-9.0`

You will need to restart for your changes to take effect.

# Wine

Bazzite does not ship with wine and you cannot install wine through ostree, so we will need a frontend to manage it, install Bottles from Bazaar if you do not have it already.


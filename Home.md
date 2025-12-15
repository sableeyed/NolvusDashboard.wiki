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

## What Proton version should I use?

GE-Proton 10.10 is generally the most stable, however if you need to interact with Nemesis Unlimited Behavior Engine, you will need to use Proton 8. If you are having issues with BodySlide try Proton 9.

## What about Gentoo?
- Compile xdelta3 with the LZMA flag
- make sure `/usr/bin/bash` exists (copy the binary from `/bin/bash` or symlink it)

## What about Bazzite?

Check the Bazzite Instructions part of the Wiki.

## Unable to download Mega Files?

Make sure your account is not locked, or try VPN, or try Anonymous Mode.

## Unable to download High Poly Head?

Same issue as on Windows. Download it manually and place it in `Cache/Downloads` and try again.

## rundll32.exe could not be started

Ignore it and press "no".

## I have issues compiling ReShade/ENB Shaders

install `d3dcompiler_47` to your prefix. Place a copy in the STOCK GAME folder if the issue persists.




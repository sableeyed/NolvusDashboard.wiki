![Nolvus Banner](https://raw.githubusercontent.com/sableeyed/NolvusDashboard/refs/heads/dev/Nolvus.Dashboard/Assets/background-nolvus-banner-orange.svg)

<div align="center">

[Wiki](https://github.com/sableeyed/NolvusDashboard/wiki) | [Download](https://github.com/sableeyed/NolvusDashboard/releases) | [Nolvus Linux Discord](https://discord.gg/Tazgf4Tr4u) | [Official Nolvus Discord](https://discord.gg/Zkh5PwD) | [Nolvus Linux Issues](https://github.com/sableeyed/NolvusDashboard/issues) | [Original Project](https://github.com/vektor9999/NolvusDashboard) | [Kofi](https://ko-fi.com/mel49542)

</div>

---

# Configuring
You should use Proton8.0-5 or a GE-Proton8.* if you want to have success with Nemesis.  **These steps will only work for the executable itself, in game menus will not work.**

You will need to create a symlink in `STOCK GAME\Data` that points to the `Nemesis_Engine` folder.

`ln -s "/path/to/MODS/mods/Nemesis Unlimited Behavior Engine/Nemesis_Engine" "/path/to/STOCK GAME/Data"`

If you are stuck at 99% you may need to delete this file `XP32 Maximum Skeleton Special Extended/meshes/actors/character/animations/XPMSE/FNIS_XPMSE_List.txt` - However I do not know what this breaks if anything.

You should set up the Binary in MO2 like so: `Z:\path\to\Nolvus Ascension\STOCK GAME\Data\Nemesis_Engine\Nemesis Unlimited Behavior Engine.exe` and leave "Start in" blank.
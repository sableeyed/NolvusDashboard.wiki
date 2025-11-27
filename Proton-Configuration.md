# Prerequisites

## Proton



### Required Software

You will need to run the following verbs on your proton prefix like so

`protontricks 489830 dotnet48 vcrun2022 dxvk corefonts d3dcompiler_42 d3dcompiler_43 d3dcompiler_46 d3dcompiler_47 -q`



### Drive Configuration

Once everything has finished installing, you need to add a new "drive" to your proton prefix.

Advanced users can do this from the command line by doing the following `ln -sf /full/path/to/Instances /path/to/steamapps/compatdata/489830/pfx/dosdevices/x:`

Or if you want to use the GUI `protontricks 489830 --gui` and then click "Select the default wine prefix" and then OK. Then select "Run winecfg". This will bring up winecfg which will let you add drives graphically. Make sure to select X as the drive letter unless you want to edit ModOrganizer.ini to use a different drive letter.

### DXVK

Download the latest version of [dxvk](https://github.com/doitsujin/dxvk)
Take d3d11.dll from the x64 folder and place it in your STOCK GAME directory. Rename this file to dxvk.dll, do not delete or rename the original d3d11.dll

Then open enblocal.ini and add the following (should already be at the top)

```
[PROXY]
EnableProxyLibrary=true
InitProxyFunctions=true
ProxyLibrary=dxvk.dll
```









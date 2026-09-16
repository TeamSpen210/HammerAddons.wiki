Due to a bug in Wine, the Windows version of the postcompiler will crash on startup when run through it, so the native Linux version must be used instead. This poses a problem for running the postcompiler through Hammer's compile configurations though, as Hammer (itself running in Wine) cannot execute the native version directly - and even if it could, file paths would be in Windows format, while the native version expects Unix paths.

This page describes a workaround to allow the native version to be run properly. It does come with some downsides - notably, the postcompiler's output can't be seen in the compile window, only through the log files - so we recommend trying the Windows version first in case the crash has been fixed in the version of Wine you're using.

> [!IMPORTANT]
> This method doesn't seem to work if you are running Hammer through Proton (rather than standalone Wine). Attempting to do so results in mangled file paths and the needed `winepath` command being inaccessible.

## Obtaining binaries

Releases of HammerAddons do not currently include Linux builds of the postcompiler. Builds can be downlaoded from [GitHub Actions](https://github.com/TeamSpen210/HammerAddons/actions), although this requires you to have a GitHub account. You can also build the repository from source.

This tutorial assumes that the postcompiler executable is located in `<game folder>/bin/linux64/postcompiler/`. If you place it somewhere else, you will need to update the paths in the scripts accordingly.

## Setting up the scripts

Create two files in `<game folder>/bin/` called `postcompiler.bat` and `postcompiler.sh`. They should contain the follwing:

`postcompiler.bat`:
```bat
@echo off
: Ensure file doesn't exist
del C:\.postcompiler_done
echo Running postcompiler, see log file for details...
start /unix ./postcompiler.sh %*
:loop
if EXIST C:\.postcompiler_done (
    del C:\.postcompiler_done
) ELSE (
    goto :loop
)
echo Postcompiler has exited.
```

`postcompiler.sh`:
```bash
#!/bin/bash
export WINEPREFIX=$(pwd)/.wine/ # Change to your own wine prefix
final_arg=""
for arg in $@
# Convert paths in arguments to Unix style
do
    if [[ $arg == "-"* ]]
    then
        final_arg="${final_arg} ${arg}"
    else
        final_arg="$final_arg $( winepath $arg )"
    fi
done
./postcompiler $final_arg
touch $WINEPREFIX/drive_c/.postcompiler_done # Create file to notify Wine we are done
```

These assume that the Wine prefix you are using for Hammer is located at `<game folder>/bin/.wine/`. If it isn't, you'll need to update the corresponding path in `postcompiler.sh`.

### What this does
The Windows batch script, which runs inside Wine, calls the Linux bash script using `start /unix`. The bash script converts Windows-style paths into their corresponding Unix ones, then calls the postcompiler with those arguments.

Since it's not possible for Wine to wait for a native program run this way to exit, rather than exiting immediately, it waits for the file `.postcompiler_done` to be created in the root of the Wine prefix. The Linux side only creates this file after the postcompiler has finished running, allowing compilation to continue at that point.

# Setting up Hammer

In your Hammer compile configurations, add the postcompiler step just like for the [[standard installation|Installation#install-postcompiler]], but set the executable path to the `postcompiler.bat` script instead of the postcompiler executable directly. Hammer won't show it in the file selection window because it isn't an EXE file, so you'll need to enter the path manually. The parameters can be left the same.

From here you can simply follow the [[normal installation guide's|Installation]] instructions for setting up the custom FGD, Hammer models, and configuring the postcompiler, as these will all be the same as on Windows.
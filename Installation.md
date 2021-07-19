# Automatic Installer

An automatic installer is available [in this repository](https://github.com/DarviL82/HAInstaller) as a standalone executable.

## Using the Installer

Get the [latest release from the repository](https://github.com/DarviL82/HAInstaller/releases/latest). After that, follow the one single step, which is selecting the game where the Addons will be installed:

![HAInstaller](https://user-images.githubusercontent.com/48654552/126181869-163ab1bf-1774-475a-bafe-199380f38926.gif)

After that, everything should hopefully install automatically.

<hr>

# Manual Installation

This installation guide will cover how to install the hammer addons specifically for Portal 2. The methods should work for other games as well, just with different directory names.

## Download HammerAddons

Download the latest release from the [releases tab](https://github.com/TeamSpen210/HammerAddons/releases).

## Install postcompiler

### Step 1
To install the postcompiler, extract the `postcompiler` folder from the download into the `Portal 2/bin` folder as `Portal 2/bin/postcompiler`. (It does not actually matter where it is extracted to. This is just to keep it all in one place)

### Step 2
In hammer, open the expert compile window and add a new step to the compile configuration.

![Image showcasing where the "new" button is located in the compile dialog. Many people seem to not be able to find it, so this illustration should hopefully make it clear](https://i.imgur.com/eOKJjRn.png)

### Step 3
Move the new step underneath the `vbsp` step. (**post**compiler means it runs after (**_post_**) the bsp step)

![The viewer can hereby see which button is used to move the step around](https://i.imgur.com/bUF2R5U.png)

### Step 4
Select the empty step and set the command to `Executable`

![This image illustrates where one can select the setting "executable"](https://i.imgur.com/EhPgEh1.png)

### Step 5
Now navigate to the `postcompiler.exe`, which is located in `Portal 2/bin/postcompiler`. If the exe file is not present in this directory, please consult [step 1](#step-1)

![Yes it's dark theme](https://i.imgur.com/jw7mDfm.png)

### Step 6
Now copy and paste `--propcombine $path/$file` into the command parameters. Make sure the step is ticked on. That's it!

![Shows how to copy paste stuff from the readme](https://i.imgur.com/OFbqRkO.png)

## Install custom fgd

To install the custom FGDs for Portal 2, copy and paste `portal2.fgd` from the download into `Portal 2/bin`. That's all there is to it!

**Note:** The custom FGDs load custom models in hammer for preview of certain entitities (Like `prop_portal`). To install, see [Install hammer models](#install-hammer-models)

## Install hammer models

### Step 1
Copy the `hammer` directory from the download into `Portal 2` (NOT `Portal 2/portal2`!!), so that it sits in `Portal 2/hammer`

### Step 2
Open `Portal 2/portal2/gameinfo.txt` and add `Game hammer` as the last line in the `SearchPaths`

Example:

```
"GameInfo"
{
	game 		"PORTAL 2"
	title 		"PORTAL 2"
	GameData	"portal2.fgd"
	gamelogo 	1

	SupportsDX8     0
	SupportsXbox360 1

	FileSystem
	{
		SteamAppId				620	
		ToolsAppId				211

		SearchPaths
		{
			Game |gameinfo_path|.
			Game portal2_dlc2
			Game portal2_dlc1
			Game platform
			Game hammer
		}
	}
}
```

That should be it!
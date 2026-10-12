<picture>
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Dark%20Theme.jpg"
    media="(prefers-color-scheme: dark)"
  />
  <source
    srcset="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Bright%20Theme.jpg"
    media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)"
  />
  <img src="https://github.com/RyanEllisDale/Tasks/blob/main/Docs/Tasks%20Title%20Bright%20Theme.jpg" />
</picture>

# Installation 

## .EXE 

> [!IMPORTANT]
> Task Tracker CLI is Windows-only for now as it uses Windows directories to create its necessary AppData folders.
> This may change in the future if Linux / Mac OS Support is introduced but for now this guide will assume you're using a Windows machine.

To use the Task Tracker CLI first you must get the appropriate .exe file, this can be sourced directly from [Releases](https://github.com/RyanEllisDale/Task-Tracker-CLI/releases) with the current version being v1.0.0 which can be found [here](https://github.com/RyanEllisDale/Task-Tracker-CLI/releases/tag/v1.0.0) or you can clone the repository using : https://github.com/RyanEllisDale/Task-Tracker-CLI.git and compile a debug / release version for your own device in an IDE of your choosing. 

> [!NOTE]
> This project was made in Microsoft Visual Studio 2022 but all the default generated files have been omitted from the repository via it's [.gitignore](https://github.com/RyanEllisDale/Task-Tracker-CLI/blob/main/.gitignore) thus you will have to re-generate the IDE specific files for whatever program you end up using.

When using the application the first argument is always the .exe name so change it to whatever you find convenient. The default name is "Tasks.exe" and so when you want to run the program you would specify "Tasks" in the terminal followed by the appropriate commands / arguments.

## Linking to PATH

Once you have a .exe in a folder of your choosing you must add that folder to your system's PATH environment variables so that your system knows where to search when trying to execute the the program. 

Control Panel » System and Security » System » Advanced System Settings » Environment Variables.

To edit the PATH environment : 
* Open the Control Panel
* Select System and Security and then navigate to the System section
* This will open the About System page in Settings, from here select "Advanced System Settings"
* This will open a System Properties menu, make sure you are in the Advanced tab and select "Environment Variables"
* Under System Variables locate and edit "Path"
* Add the folder where the .exe is stored into your Path Environment Variable then click Ok







# WIP
Note(s):
* All the information is only valid for the latest version of AutoID3000.

# Installation Configuration
### 1\. Game Version
AutoID3000 is guaranteed to work with only the following game version(s):
* Grand Theft Auto: San Andreas 1.0 US with the 1.0 US HOODLUM crack.

### 2\. Installing Silent's ASI Loader
Download and install [Silent's ASI Loader](https://www.gtagarage.com/mods/show.php?id=21709).

### 3\. Installing AutoID3000
Download [AutoID3000](https://gtaforums.com/topic/979214-asi-autoid3000).
Install it by placing the '#AutoID3000.asi' file in the game folder.

Note(s):
* AutoID3000 must be installed in the game folder; any other method may result in errors.
* Whenever the game starts with AutoID3000 installed, a folder named 'AutoID3000' will be created in the game directory, containing the following subfolder(s):
    * 'backups': Contains the file(s) of integrated mod(s), temporarily backed-up before being modified.
    * 'logs': Contains many log files with information that may be useful for debugging.
    * 'storage': Contains the file(s) of integrated mod(s), permanently backed-up before being modified.

    And the following file(s):
    * 'uninstall.bat': A Windows Batch script that will give instructions on how to uninstall AutoID3000.

### 4\. Installing Mod Loader (Optional)
Download and install [Mod Loader](https://gtaforums.com/topic/669520-mod-loader). For AutoID3000 to be able to detect that you have installed Mod Loader, it must be installed in one of the following location(s):
* The game folder.
* The 'scripts' folder in the game folder.

Note(s):
* The location(s) above are sorted by priority from highest at the top to lowest at the bottom.
* Mod Loader may be optional to install for AutoID3000, but many mods adapted to AutoID3000 will probably require it.

### 5\. Installing fastman92 Limit Adjuster (Optional)
Download and install [fastman92 Limit Adjuster](https://gtaforums.com/topic/733982-fastman92-limit-adjuster). For AutoID3000 to be able to detect that you have installed fastman92 Limit Adjuster, it must be installed in one of the following location(s):
* The game folder.
* The 'scripts' folder in the game folder.
* If Mod Loader is installed, then the "fastman92 Limit Adjuster" folder in the 'modloader' folder in the game folder.

Note(s):
* The location(s) above are sorted by priority from highest at the top to lowest at the bottom.
* fastman92 Limit Adjuster may be optional to install for AutoID3000, but many mods adapted to AutoID3000 will probably require it.
* AutoID3000 will show a message if fastman92 Limit Adjuster is not detected but is required by any installed mods adapted to AutoID3000.

### 6\. Installing Open Limit Adjuster (Optional)
Download and install [Open Limit Adjuster](https://gtaforums.com/topic/736512-open-limit-adjuster). For AutoID3000 to be able to detect that you have installed Open Limit Adjuster, it must be installed in one of the following location(s):
* The game folder.
* The 'scripts' folder in the game folder.
* If Mod Loader is installed, then the "Open Limit Adjuster" folder in the 'modloader' folder in the game folder.

Note(s):
* The location(s) above are sorted by priority from highest at the top to lowest at the bottom.
* Open Limit Adjuster is optional to install for AutoID3000, and any mods adapted to AutoID3000 will use fastman92 Limit Adjuster if Open Limit Adjuster is not detected.

# File Specification
## File Search
AutoID3000 will search for files having the AUID3 extension in the following location(s):
* All of the folders in the game folder and all of their subfolders and so on, excluding the following folder(s):
	* The 'AutoID3000' folder in the game folder and all of its subfolders and so on.
	* The 'modloader' folder in the game folder and all of its subfolders and so on.
* If Mod Loader is installed, then the 'modloader' folder in the game folder and all of its subfolders and so on, with certain files and folders and all of their subfolders and so on being ignored based on the current Mod Loader configuration such as the currently-active profile, the currently-active list of ignored mods, et cetera.

Note(s):
* Text casing of the file's extension does not matter.

## File Format
An AUID3 file must contain text with the following formatting to be functional:
1. An [AutoID3000 section](https://github.com/HzanRsxa2959/AutoID3000/wiki/AutoID3000#autoid3000-sections).
2. One of the following:
	* The AutoID3000 section-terminator.
	* The end of the file.
	* Another AutoID3000 section.

All the text between 1. and 2. will be processed according to the AutoID3000 section above it. Universally, each occurrence of "<_AUID3 file's name_>" will be replaced with _AUID3's ID_. AutoID3000 will show a message if _AUID3's ID_ is undefined.

Note(s):
* Text casing of the AutoID3000 section(s) does not matter.

## File Name
The name of an AUID3 file plays an important role in its function:

## The first character is '$' (a dollar)
No ID will be assigned to to the file's name and no FLA value(s) will be automatically configured.

## The first character is '_' (an underscore) or '^' (a caret)
A killable model ID will be assigned to the file's name and the following FLA value(s) will be automatically configured:
* `flc:`
* `id limits:count of killable model ids:800:10000`

### The first character is '_' (an underscore)
A killable model ID will be assigned to the file's name and the following FLA value(s) will be automatically configured:
* `fla:`
* `@ide limits:ped models:278:1` (for each file)
* `flc:`
* `ped streaming:pedgrp peds per group:21:210`

### The first character is '^' (a caret)
A killable model ID will be assigned to the file's name and the following FLA value(s) will be automatically configured:
* `fla:`
* `@dynamic limits:vehiclestructs:50:2500`
* `@ide limits:vehicle models:212:1` (for each file)
* `handling.cfg limits:number of standard lines:210:1` (for each file)
* `flb:`
* `car streaming:accept any id for car generator`
* `handling.cfg limits:apply handling.cfg patch`
* `special:make paintjobs work for any id`
* `addons:enable vehicle audio loader`
* `flc:`
* `car streaming:cargrp cars per group:23:63`
* `other limits:vehicle colors:128:255`

    ### The second character is 'b'
    The following FLA value(s) will be automatically configured:
    * `fla:`
    * `handling.cfg limits:number of bike lines:13:1` (for each file)

    ### The second character is 'f'
    The following FLA value(s) will be automatically configured:
    * `fla:`
    * `handling.cfg limits:number of flying lines:24:1` (for each file)

    ### The second character is 'w'
    The following FLA value(s) will be automatically configured:
    * `fla:`
    * `handling.cfg limits:number of boat lines:12:1 (for each file)`

## The first character is '&' (an ampersand)
A weapon type ID will be assigned to the file's name and the following FLA value(s) will be automatically configured:
* `fla:`
* `@ide limits:weapon models:51:1` (for each file)
* `weapon limits:weapon type loader, number of type ids:70:1` (for each file)
* `flb:`
* `weapon limits:enable weapon type loader`

Note(s):
* An understanding of [AutoID3000 section(s)](https://github.com/HzanRsxa2959/AutoID3000/wiki/AutoID3000#autoid3000-sections) is recommended to make better sense of the automatically-configured FLA value(s) provided above.
* Text casing of the file's name matters.
* It is recommended to not use any special characters such as !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~ in an AUID3 file's name unless instructed otherwise because such characters, presently or in the future, can be reserved for special cases as shown above.

# AutoID3000 Sections

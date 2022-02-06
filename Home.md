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
The name of an AUID3 file plays an important role in its functioning:

## The first character is '$' (a dollar)
No ID will be assigned to to the file's name and no FLA values will be automatically configured.

## The first character is '\_' (an underscore) or '^' (a caret)
A killable model ID will be assigned to the file's name and the following FLA value(s) will be automatically configured:
* `flc:`
* `id limits:count of killable model ids:800:10000`

### The first character is '\_' (an underscore)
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
* It is recommended to not use any special characters such as **!"#$%&'()\*+,-\./:;<=>?@[\\]^\_\`{|}~** in an AUID3 file's name unless instructed otherwise because such characters, presently or in the future, can be reserved for special cases as shown above.

# AutoID3000 Sections

# Mod Loader Support
The following methods are available as of now for your mod to add Mod Loader support:
1. [Regular](https://github.com/HzanRsxa2959/AutoID3000/wiki/Home/#regular)
2. [Extension](https://github.com/HzanRsxa2959/AutoID3000/wiki/Home/#extension)
3. [Folder](https://github.com/HzanRsxa2959/AutoID3000/wiki/Home/#folder)

Note(s):
* Every method enforces priority unless specified otherwise.
* To minimize conflict between extensions, it is highly recommended to use a unique one for your mod's custom files.
* All the methods above can be combined by the mod-maker, user or both.

## Regular
Does not enforce priority. To use this, do not follow any of the other methods.

## Extension
The files must have an extension that is prefixed with "**\_ml\_**", e.g., with names such as "**modfile1._ml_modext1**", "**modfile1._ml_modext1**", "**modfile1._ml_modext2**" etc.

## Folder
The files must be inside a folder named "**\_modloader\_**", e.g., with paths such as "**\_modloader\_/modfile1.modext1**", "**\_modloader\_/modfile2.modext1**", "**\_modloader\_/modfile1.modext2**" etc.

## Working
Before Mod Loader starts, AutoID3000 copies the file **./AutoID3000/AutoID3000ML.dll** to the **./modloader/.data/plugin/gta3** folder if it doesn't exist or is different.
Then, it catches all files that Mod Loader has found and generates a list of them all- until the game loads, at which point it stops.
Afterwards, this list can be used by any mod through [exports](https://github.com/HzanRsxa2959/AutoID3000/wiki/Home/#exports).

## Exports
* ```const char **getFiles(const char *extension, int *amount)``` Get pointer to and size of array to pointers to paths of all files with given extension. Utilized caching, so there shouldn't too much of an issue with performance.
* ```getStem(const char *path, char *stem)``` Get stem (filename without extension) from given path.
* ```getParent(const char *path, char *parent)``` Get parent path from given path.

## Examples
## CLEO
Here is a CLEO script that counts all INI files inside Mod Loader by opening them for reading:
```
{$CLEO .cs}

32@ = 0

if 0AA2: 0@ = load_dynamic_library "AutoID3000ML.dll" //load the library
then
    0AA3: free_dynamic_library 0@
    if 0AA4: 1@ = get_dynamic_library_procedure "getFiles" library 0@ //const char ** getFiles(const char *extension, int *amount)
    then
        0AC7: 2@ = var 2@ pointer //get a pointer to pass for amount of files
        0AA7: call_function_return 1@ num_params 2 pop 2 2@ ".ini" 3@ //remember: parameters are reversed in CLEO
        //3@ now contains a pointer to an array of pointers to path of every file with extension ".ini"
        if 2@ > 0
        then
            2@-- //make zero-indexed for array
            for 4@ = 0 to 2@ //loop over all found files
                0A8E: 5@ = 4@ + 0x4 //size of pointer
                0A8D: 5@ = read_memory 5@ size 4 virtual_protect 0 //get const char * from const char **
                //5@ now contains a string pointer to the path of the file
                //the path is relative to the game directory
                if 0A9A: 6@ = open_file 5@ mode "rt" //try to open the file
                then
                    //read the file or something
                    32@++
                    0A9B: close_file 6@ //close it when done
                end
            end
        else
            //none found
        end
    end
else
    //not installed
end

0ACE: show_formatted_text_box "Found %d files." 32@

0A93: terminate_this_custom_script
```

## MoonLoader
Call these functions at **main** or later.

## ASI
Call these functions at **Events::initGameEvent.after** or later.
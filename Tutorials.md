# File Specification
AutoID3000 will search for files having the AUID3 extension in the following locations:
* All of the folders in the current working directory and all of their subfolders and so on, excluding:
    * The 'AutoID3000' folder in the current working directory and all of its subfolders and so on.
    * The 'modloader' folder in the current working directory and all of its subfolders and so on.
* If Mod Loader is installed, then the 'modloader' folder in the current working directory and all of its subfolders and so on, with certain files and subfolders and all of their subfolders and so on being ignored based on the current Mod Loader configuration such as the currently-active profile, the currently-active list of ignored mods, et cetera.

An AUID3 file must contain text with the following formatting to be functional:
* An [AutoID3000 section](https://github.com/HzanRsxa2959/AutoID3000/wiki/AutoID3000#autoid3000-sections).
* One of the following:
    * The AutoID3000 section-terminator.
    * The end of the file.
    * Another [AutoID3000 section](https://github.com/HzanRsxa2959/AutoID3000/wiki/AutoID3000#autoid3000-sections).

# AutoID3000 Sections

# How AutoID3000 Works
1. Reads the game's data files (including inside Mod Loader if installed) and generates a list of free IDs.
2. Searches the whole game directory (excluding the folders 'AutoID3000' and 'modloader') for files with the extension AUID3. If Mod Loader is installed, searches inside the 'modloader' folder using a special algorithm.
3. Assigns a free ID to each AUID3 file based on its name.
4. Reads each AUID3 file and generates a map with the new file's path as its key and an array of the new file's lines as its value.
5. Scans each line, modifying it by replacing all occurrences of <_AUID3's name_> with its IDs.
6. Creates all the new files at their respective locations and writes to them their modified lines.
7. 
## Organization
Nice you want to contribute new content! New modules, that is entries, passageways or rooms are added by creating the model's schematic in Minecraft, setting up the describing .yml file and adding the rooms .yml file name to the overall config.yml.  
To add your new room to the repo, it is necessary to create a new development branch, create and add the files as described below, and do the testing. All this is quite like changing code, as described [[here|Software-change-process]] in detail.

### Steps in Minecraft
1. In order to be able to save your design work in MC, the plugin WorldEdit (or FastAsynchronousWorldEdit) must be running on the server. You can therefore either design on our online server together with other, or run a local server to connect to, as described [[here|]] for the purpose of debugging.
1. Firstly, be sure to look EAST in MC (hit F3) when facing you future module entry. This is important for the correctness of relative coordinates. Then design whatever module you like. You can even use [online schematic databases](www.minecraft-schematics.com) for inspiration or as a basis!
1. Then save the .schematic file:
  1. Get the tool to mark areas: `//wand`, and (as OP) the right to do so: type `/wea`.
  1. A leftclick with the tool marks the first corner of a volume in MC space. When facing the entry choose the foremost block in the lower left of your module's area. This will be the origin of our relative module coordinates.
  1. A rightclick marks the second corner of the volume. Use the hindmost upper right block of the area you wish to save.
  1. Type `//copy` to save the area to the clipboard and create the file via `//schematic save <filename>`.
  1. If on our online server, you may want to `//paste` on of our 'original' signs above your creation to mark is as valuable.

ℹ️ The relative position to your character when using `//copy` is then also used to `//paste` it again. If you got the direction (east, remember?) wrong, you can use `//rotate 90` to rotate the copy in your clipboard before pasting.

### Steps outside Minecraft
1.The created schematic file can be found under `<server folder>/plugins/WorldEdit/schematic/<someNumber>`. The last folders name seems to be somewhat randomly generated, just look whether your schematic is in there. Get the .schematic file using [[FTP|Setting-up-our-server]] or your local explorer and move the file to  `<server folder>/plugins/ProjectXXX`
1. Go to our 'Server_files/plugins/ProjectXXX' folder in the repo and copy & rename the TEMPLATE.yml. This is where the description of the room, following the yaml syntax is saved. You may rename the file like you want, e.g. "passWay_netherbricks.yml", just remember to add that name to the room list within the 'config.yml' if you want it to be included in the random selection.
1. The content of the .yml file is commented (lines with '#') in the template file. You will need to measure some relative distances of your model in Minecraft coordinates, always using the lower left and foremost block as reference (origin of the relative coordinates). You will have to use these coordinates to define, e.g. the entry, spawn positions and so on. Just use the Minecraft "F3" display and look for the line "Looking at:" (Global coordinates in the world!) and calculate the relative coordinates by subtracting the origin. You may use the 'Module_Coordinates.xlsx' Excel sheet to do the calculations and document the numbers. This is a bit of a tedious step, but necessary. It may well be partly automated as commands of our plugin in the future.

ℹ️ Please make sure to use the exact syntax (format of numbers etc.) as in the template when creating the new .yml! For example, a `1` instead of a `1.0` in a vector will not be recognized and throw an error when being loaded! Also the number of white-spaces must be correct (two white-spaces per sub-category of a value). For editing, you may use an [[eclipse plugins|Setting-up-the-workspace]] or a simple editor, like "Notepad++".

### Testing your module
* To test the schematic and the correctness of the data you entered in the describing .yml, you will want to add the yml file name to the "config.yml" and start a local server, or upload the new files to the online server. Also consider removing some of the other entries of the config.yml, to make it more likely you new module is chosen.
* Keep an eye out for wrong coordinates and errors. Errors during loading will be displayed on the console output. This will open automatically on your local server and viewed via the hoster website for the online server. If possible try and test your new content locally, before uploading.
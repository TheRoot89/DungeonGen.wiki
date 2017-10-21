## Organization
Nice you want to contribute new content! New modules, that is entries, passageways or rooms are added by creating the model's schematic in Minecraft, setting up the describing .yml file and adding the rooms .yml file name to the overall config.yml.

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
1.The created schematic file can be found under `<server folder>/plugins/WorldEdit/schematic/<someNumber>`. Get this using [[FTP|Setting-up-our-server]] or your local explorer and move the file to  `<server folder>/plugins/ProjectXXX`
1. TODO
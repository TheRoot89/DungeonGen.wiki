# The 'Module' class
'Module' is our base class for all schematic based dungeon parts we want to place. It implements all the base features, like placing itself, but is an abstract class, i.e. no object of type 'Module' may be created directly. It is thus the base implementation to server as a super class for our more specific module types, as listed below.  
Each module (subclass) in-game consists of a schematic-file to be loaded into the world and describing YAML file, detailing properties, such as relative Coordinates of the schematics features, enemies etc.

## Relative and global coordinates
During design and saving of a new module as schematic, the relative coordinates (x,y,z) measured from the origin of the schematic have to be calculated and entered into the YAML. The origin is defined as the lowermost, front, left block of the schematic, facing its entry. In order to measure the coordinates correctly via the 'looking at' property of the MC debug display (F3), you have place the module so you face east, when looking at its entry.  
After placement of the module into the world (rotating it as required), it is possible to get the global (world) coordinates relating to each relative coordinate via the <toGlobal(Vector)> function. This is important, as subsequent spawning of blocks or entities using the server has to point to a location in world coordinates. An example is the spawning of a redstone block at the right position within a module, triggering some mechanism.

## Loading of module properties
The base properties, like positions and dimensions of entry and exit or the schematic file name, are stored in YAML files, whose names have to be listed within the plugins genereal 'config.yml'. Each type of rooms has these, so they are loaded by the 'Module' class' <loadConfig()> function. This function is overwritten by subclasses of 'Module' to load their own special properties, but the original superclass method has to be called first in order to load the base parameters!

# Subclasses
* [[Passageway|PassageWay-module]]
* [[Room|Room-module]]
* [[BattleRoom|BattleRoom]]
* [[PlatformRoom|PlatformRoom]]

# The Placement System

Here you can find a short overview of the files and folders within our repository:
* '_.settings_' folder: contains eclipse settings for the project. Does not need to be modified normally.
* '_README.md_': is a file for GitHub to disply infos on the repository.
* '_.gitignore_': This text file contains the names of files or folders that should not be tracked by Git, although present in the workspace. This includes the specific settings you apply while you [[set up your workspace|Setting-up-the-workspace]] which are specific for your system.
* '_Server_files_' folder: contains valuable files for setting up a local or hosted server:
  * _eula.txt_: hast to be there in order for the server to start
  * _start.bat_: starts the server by calling the spigotXXX.jar file with Java. This is for running the server yourself on a local machine. The online hoster starts the server with their own script, as explained [[here|Setting-up-our-server]].
  * _start\_debug.bat_: also starts the server but waits for a debugger to connect. A debugger is used to monitor what the code does line by line.
  * _plugins_ folder: contains the plugins our server needs, including the fast WorldEdit variant and our plugin .jar as well.
    * _ProjectXXX folder: contains the data our plugin needs: schematic files, describing .yml files for every module and a config.yml which saves the options set in our plugin, e.g. which modules to use.
* '_src_': contains the source code and extra files needed by the code that will be saved within the .jar we produce.
  * _dungeonGen_: is a folder corresponding to a code package in Java. The main source code lies here: different .java files.
  * _org\_rosettacode_: is a package we borrowed from another repository, containing code for maze generation.
  * _scheduledTasks_: is a package containing small task classes we use in our code, but want to keep separately to organize it better.
  * _config.yml_: is loaded and copied to the plugins folder if there is no other config.yml already present. This ensures the plugin will work, although the config.yml saved here might be outdated and not all rooms included.
  * _plugin.yml_: is a file required by minecraft to be in our final .jar. It describes which commands a plugin provides, it's name, version etc.
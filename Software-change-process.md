This page describes step by step how a typical software change works. This consists of branching off the current code, implementing changes, testing and merging these additions back to the master branch. If you want to know more about the whole repository business - there are many nice tutorials for Git out there :shipit:

## 1. Preparation
* If you want to work on one of our tasks listed as a card under "projects", go ahead and move the card to "in progress" or even create an issue of it if you want to discuss on this task with other contributors.
* Be sure you have a working workspace. For eclipse this is covered [[here|Setting-up-the-workspace]].
* In eclipse, open your project and ask the server for changes by clicking "Fetch" (Yellow cloud with green arrow pointing down)

## 2. Create a branch
* Be sure you branch your code off the most current master version. For that, ensure 'master' is displayed after the project name in the project explorer. If you are not on 'master', change to it by clicking on "Check out", select 'master' from the list and confirm. After that click "Pull" to get the latest version.
TODO: add screenshot
* Click on "Check out", select master (this will be the code version you branch off) and then click on "Create new branch". In the following dialog, you can give your branch a name, e.g. 'feature_something_task_something' and confirm. The will now automatically "Check out" the branch, switching the project to it (notice the branch name in the project explorer). All changes to the code will now have no impact on 'master' - you can play around!

## 3. Implement your changes
* Depending on the task, this may include adding files to the plugin folder (like schematics and ymls) or changing and adding to the source code.
* After each step in development you think is worth keepting a snapshot of (like the first version of a new feature which is not tested yet) you may want to create a 'commit'. A commit is a snapshot of all files at this point. A series of commits on one branch documents the work being done, each represented by a know in the [network graph](https://github.com/TheRoot89/DungeonGen/network).  
To create a commit, look at the 'Git staging' view. TODO: screenshot
Here a list of all added or changed files since the last commit is kept. You then have to add the files you want to include in this commit message (normally all of them), by dragging and dropping on the entries from 'unstaged' to 'staged'.
Then add a short message describing you changes at the right (e.g. 'Initial implementation') and click on "Commit and Push". By pushing as well as commiting you upload these changes to the server as well - you commit will then be visible as code and in the [network graph](https://github.com/TheRoot89/DungeonGen/network).

## 4. Test your code
* This is an important step - everyone makes mistakes (i.e. creates 'Bugs') and we should try to find as many of them as possible before we add our new code or content back to the main 'master' branch. The goal is, that the master branch contains no bugs :)
1. Getting the new server files:
  * If you made changes to the code, you have to create the new .jar file of our plugin and add it to the "Plugins/" folder of the server. This is done by right-clicking the project's name in the project explorer, choosing "Export" and then selecting the Jar-file option. You may enter the final you location you need the file to be as the target path, which will also be saved by eclipse for later. Click finish.
  * If you only added rooms, the .jar file is the same. But you have to copy over you new or modified files to the server's "plugins/ProjectXXX/" folder.
2. Running the server:
  * You do not have to stop the server for adding or changing files. These were loaded when the server started and are not in use while the server runs. The files may thus be replaced any time.
  * Online server: This is hopefully already running. If not, go to the hoster web-interface and start it up. For changing files you have to use FTP.
  * Local server: The repo already contains all files needed for a local server in it's "Server_files" folder. Just copy that folder somewhere (a lot of files will be created, so it is better to not run it in your project folder) and click the "start.bat". A console should open explaining what the server does.
3. Testing:
  1. Just start your MC and join the server you test on. For you local server the address always is "localHost".
  1. If you changed our plugin, type `/reload` to tell the server to start all plugins anew.
  1. Use the plugin as intended and see whether you new features or content works as intended.

## 5. Proper debugging:
Sometimes it is not easy to see what is going wrong in the code. You will need more insight what is happening while it is executed:
  * Error messages and debug output: If a real error in the code happens (like a .yml is not written correctly) the plugin will crash (be stopped by the server) and the according error output is printed to the console. You may need some help with this initially, but you can find the point where things went wrong and even read out the file and line number in the source code where things went wrong. At this point you will often see that you, for example, mistyped something. TODO: add image of error message
  * Debugging:
    * This is the process of being able to go through your code step by step and see how things (including variables/objects) change. In a normal program, which would then be started through Eclipse, you would click the 'Bug' icon and set so-called 'Breackpoints' to certain lines (right-click in the area left of the line number and "Toggle Breackpoint"). The code execution would then stop at the breakpoint line and show you the state of the program at that point in time. To see the eclipse views that list e.g. variables, you have to switch to the 'Debug perspective' (again a bug icon amongst the icon for the java perspective you are used to).
Since we cannot start the plugin from eclipse alone (without the minecraft server), we have to 'hook' into the execution of the plugin. Luckily, there is a command while starting a given java application that provides such a hook.
    * Setup in eclipse: Go to the small arrow next to the Debug button and select "Debug Configurations". Add a new one after having selected "Remote Java Application". In this new Debug configuration, be sure the correct Project is entered, the "Connection type" is set to "Standard", the Host is "localhost" and the Port is "5005". In the "Common" tab you want to check the box for displaying this among your favorites, so it is selectable directly from the little bug icon representing a debug run.
    * How to debug something: Now start your server and plugin version as usual, but using the "start_debug.bat" to fire it up. The server will now wait for a Debugger to connect, before it continues executing its code. Now start the debugging in eclipse by starting the debug profile we created in the step before. If eclipse does not do so for you, change to the 'Debug perspective'. Also, in your source code, set a breakpoint where you want to halt execution. Once the code reaches that position (you will probably be in minecraft, causing the code to be executed by playing the plugin) it will stop and eclipse will show an arrow at the line of code where the breakpoint is. This is the current position of execution in the code. You can now inspect variables and do step-by-step executions of the code by hitting "step over". Via "step in" you can also enter calls to other parts of the code. You will be able to see exactly where something goes wrong :)

## 5. Merging your code with 'master'
You will probably create one or more 'commits' while you find and correct bugs. As soon as you think everything is working as it should (be sure to also test whether your code works in special cases!), you can request to have it added to the main development branch, 'master'. This 
* Upload your development branch by 'pushing' to our online repo. In the network graph, you will then see your latest commit as the tip of your branch, running in parallel to the mater branch.
* To request a merge, go to [Pull requests](https://github.com/TheRoot89/DungeonGen/pulls) and create a new Pull request with "master" as 'base'. It is a bit tedious to describe all the things possible when merging here, so just go ahead and ask someone to go through the process with you :)
* After the merge (new files are added, changes are inserted in the code), you will see in the network graph, that your branch now flows into the main branch. When everything works fine after a while, you may delete the development branch you used altogether from the branches overview [here](https://github.com/TheRoot89/DungeonGen/branches).